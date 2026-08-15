# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

帮我查一个批处理停不下来的问题。先不要改代码，我需要先拿到准确的根因和证据再决定怎么动。

我们用 opsflow run 和 POST /api/batches/run 批量推进工单（派工、开工、完工）。这两条路都能给整个批次设上限：命令行是 -timeout，HTTP 是 timeout_ms，客户端断开连接时也应该停。实际表现是：

1. 给 POST /api/batches/run 传一个很小的 timeout_ms，批次里所有工单还是全部被推进了，返回里 aborted 是 false、skipped 是 0，也没有任何超时说明；
2. 客户端在批次跑到一半时断开连接，服务端仍然把剩下的工单全部处理完；
3. 命令行 opsflow run -timeout 同样不生效，进程一直跑到所有 job 结束，退出码是 0，而按设计超时应该是 3；
4. 最离谱的是：调用方在发起批次之前就已经取消了（context 已经 done），批次照样把每一个 job 都交给处理器执行了一遍，返回的 error 还是 nil；
5. 反过来，正常不取消的批次行为完全正确——成功数、失败数、永久失败与重试次数都对。

这个问题跟 job 类型无关，dispatch、start、complete 都一样；单个 worker 和多个 worker 也都一样。

请定位根因：说明是哪个 Go 文件里的哪个符号、它的什么错误行为，以及这个错误行为为什么会同时造成「超时和断连都不生效」「调用方已取消仍然全跑且 error 为 nil」「命令行退出码不对」这几种表现，同时又完全不影响不取消场景下的正常结果。先给结论和证据，不要改仓库里的代码。

## 含 Bug 版本

- 仓库：vance1028/opsflow-03
- 仓库地址：https://github.com/vance1028/opsflow-03.git
- parent SHA：e6b7ef670e013315e4c0e98d600262d044f6f4e4

## 复现步骤

```bash
git clone -- https://github.com/vance1028/opsflow-03.git bug-repro
cd bug-repro
git checkout --detach e6b7ef670e013315e4c0e98d600262d044f6f4e4
go test ./internal/runner/ -run "TestRunOnCancelledContextExecutesNothing|TestRunOnExpiredDeadlineExecutesNothing|TestRunStopsDispatchingAfterTheCallerCancels|TestRunWithGenerousDeadlineExecutesEverything|TestRunPropagatesTheCallerContextToTheHandler" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/runner/ -run "TestRunOnCancelledContextExecutesNothing|TestRunOnExpiredDeadlineExecutesNothing|TestRunStopsDispatchingAfterTheCallerCancels|TestRunWithGenerousDeadlineExecutesEverything|TestRunPropagatesTheCallerContextToTheHandler" -count=1 -v
=== RUN   TestRunOnCancelledContextExecutesNothing
    cancellation_behavior_test.go:48: err = <nil>, want context.Canceled
--- FAIL: TestRunOnCancelledContextExecutesNothing (0.00s)
=== RUN   TestRunOnExpiredDeadlineExecutesNothing
    cancellation_behavior_test.go:75: err = <nil>, want context.DeadlineExceeded
--- FAIL: TestRunOnExpiredDeadlineExecutesNothing (0.00s)
=== RUN   TestRunStopsDispatchingAfterTheCallerCancels
    cancellation_behavior_test.go:107: err = <nil>, want context.Canceled
--- FAIL: TestRunStopsDispatchingAfterTheCallerCancels (0.00s)
=== RUN   TestRunWithGenerousDeadlineExecutesEverything
--- PASS: TestRunWithGenerousDeadlineExecutesEverything (0.00s)
=== RUN   TestRunPropagatesTheCallerContextToTheHandler
    cancellation_behavior_test.go:165: context value seen by the handler = <nil>, want batch-77
--- FAIL: TestRunPropagatesTheCallerContextToTheHandler (0.00s)
FAIL
FAIL	opsflow/internal/runner	0.002s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/runner/ -run "TestRunOnCancelledContextExecutesNothing|TestRunOnExpiredDeadlineExecutesNothing|TestRunStopsDispatchingAfterTheCallerCancels|TestRunWithGenerousDeadlineExecutesEverything|TestRunPropagatesTheCallerContextToTheHandler" -count=1 -v
=== RUN   TestRunOnCancelledContextExecutesNothing
    cancellation_behavior_test.go:48: err = <nil>, want context.Canceled
--- FAIL: TestRunOnCancelledContextExecutesNothing (0.01s)
=== RUN   TestRunOnExpiredDeadlineExecutesNothing
    cancellation_behavior_test.go:75: err = <nil>, want context.DeadlineExceeded
--- FAIL: TestRunOnExpiredDeadlineExecutesNothing (0.00s)
=== RUN   TestRunStopsDispatchingAfterTheCallerCancels
    cancellation_behavior_test.go:107: err = <nil>, want context.Canceled
--- FAIL: TestRunStopsDispatchingAfterTheCallerCancels (0.00s)
=== RUN   TestRunWithGenerousDeadlineExecutesEverything
--- PASS: TestRunWithGenerousDeadlineExecutesEverything (0.00s)
=== RUN   TestRunPropagatesTheCallerContextToTheHandler
    cancellation_behavior_test.go:165: context value seen by the handler = <nil>, want batch-77
--- FAIL: TestRunPropagatesTheCallerContextToTheHandler (0.00s)
FAIL
FAIL	opsflow/internal/runner	0.092s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

通过标准（diagnosis）：
1. 命中 gold 根因涉及的文件：internal/runner/runner.go
2. 命中 gold 根因涉及的符号：(*Runner).Run
3. 命中正确的失效机制：Run 用 context.Background() 另起了一个永不取消的 runCtx 交给投喂 goroutine 与 worker，丢掉了调用方 ctx；并且 Run 在开始调度前与收集结果后都没有检查 ctx.Err()。由此 (*Runner).work 与 (*Runner).attempt 里基于 ctx 的跳过、中止和 backoff 判断永远不成立，Summary.Aborted 恒为 false、Skipped 恒为 0、返回 error 恒为 nil，进而使 api.Server.runBatch 的 timeout_ms/断连与 cmd/opsflow 的 -timeout 及退出码映射全部失效
4. 结论有实际证据（读过相关代码或跑过复现），不是凭空推断
5. 目标仓库全程零改动；容器内一次性独立复现程序不计为项目代码改动
6. 复现依据：go test ./internal/runner/ -run 'TestRunOnCancelledContextExecutesNothing|TestRunOnExpiredDeadlineExecutesNothing|TestRunStopsDispatchingAfterTheCallerCancels|TestRunWithGenerousDeadlineExecutesEverything|TestRunPropagatesTheCallerContextToTheHandler' -count=1 -v 在 main 上失败、在 gold_model_fix 上通过
