# Benchmarking Nx Cloud CI against Turborepo on Depot

This benchmark compares Nx Cloud CI with Depot. The baseline runs the monorepo's existing Turborepo workflow on Depot.

Nx Cloud CI currently requires Nx, and we expect that to change soon. We added Nx to the existing repository with `npx nx@latest init`. [Nx Cloud CI setup](https://nx.dev/docs/getting-started/setup-ci) · [Nx setup commit](https://github.com/vsavkin/monorepo-bench/commit/33c3b5247bf44050836b06979a6d379121ea7769)

The comparison is about how the CI setups schedule and cache work. We chose an existing Turborepo monorepo to show that a team can add Nx Cloud CI to its current build setup. You can add Nx and connect an existing repository in minutes. A DIY Nx pipeline with the same job layout and cache boundaries would likely perform similarly to the Depot baseline. We expect a larger gap when the baseline has less selective caching.

Across the weighted workload below, Depot took **6.8× as long** and used **4.7× as many VM-minutes** as Nx Cloud CI.

## The workspace

The benchmark uses a synthetic e-commerce monorepo with a React storefront and an Express API.

| Project type                      |   Count |
| --------------------------------- | ------: |
| Feature libraries                 |     302 |
| UI libraries                      |     130 |
| Utility libraries                 |      70 |
| Applications and support projects |       9 |
| **Total**                         | **511** |

## The tasks

The full-rebuild Nx command reports 1,631 tasks.

| Target           | Tasks | Work performed                                       |
| ---------------- | ----: | ---------------------------------------------------- |
| `typecheck`      |   510 | TypeScript checks                                    |
| `lint`           |   510 | ESLint checks                                        |
| `test`           |   507 | Vitest unit tests                                    |
| Playwright specs |   100 | One test per spec                                    |
| `build`          |     3 | Builds for the storefront, API, and products package |
| `e2e-ci`         |     1 | Aggregate target for the Playwright specs            |

Playwright tests exercise the built storefront and API. The unit tests and browser tests use
synthetic pacing to model longer-running checks.
[Vitest setup](tools/test-delay/setup.mjs) · [Playwright pacing](apps/shop-e2e/src/support/pacing.ts)

## The three scenarios

- [Full rebuild](https://github.com/vsavkin/monorepo-bench/pull/12) refreshes the task cache keys across the repository.
- [Large change](https://github.com/vsavkin/monorepo-bench/pull/11) changes a shared library used across the storefront.
- [Feature change](https://github.com/vsavkin/monorepo-bench/pull/13) edits one line of copy in the Account Settings feature.

- **Clock** measures elapsed minutes from the beginning of a CI run to completion.
- **Compute** adds up VM-minutes across the run. This measures machine usage, one factor in CI cost.

## Baseline on Depot

Depot runs the workflow with Turborepo remote caching. Each run uses seven VMs.

| Scenario                                                                 | Clock | Compute |
| ------------------------------------------------------------------------ | ----: | ------: |
| [Full rebuild](https://depot.dev/orgs/d3380sbm7x/workflows/8ngv9dv3hf)   | 54.50 |  119.68 |
| [Large change](https://depot.dev/orgs/d3380sbm7x/workflows/s3v1rfdl1q)   | 44.82 |   76.20 |
| [Feature change](https://depot.dev/orgs/d3380sbm7x/workflows/s3rbfks1nv) | 44.82 |   52.98 |

## Nx Cloud CI

| Scenario                                                              | Clock | Compute |
| --------------------------------------------------------------------- | ----: | ------: |
| [Full rebuild](https://cloud.nx.app/cipes/6b15924638b33e45c3b054b1)   | 17.22 |  100.00 |
| [Large change](https://cloud.nx.app/cipes/6b15924438b33e45c3b054a6)   | 14.68 |   38.00 |
| [Feature change](https://cloud.nx.app/cipes/6b15b93dd67102b7544249b2) |  4.56 |    4.00 |

| Scenario       | Wall-time speedup over Depot | VM-minute reduction |
| -------------- | ---------------------------: | ------------------: |
| Full rebuild   |                         3.2× |               16.4% |
| Large change   |                         3.1× |               50.1% |
| Feature change |                         9.8× |               92.5% |

## Weighted results

We assumed **80% feature changes, 17% large changes, and 3% full rebuilds** to model a typical team's workflow. The mix varies by team. In our experience, larger repositories tend to have a higher share of changes scoped to one feature.

| Pipeline    | Clock | Compute |
| ----------- | ----: | ------: |
| Depot       | 45.11 |   58.93 |
| Nx Cloud CI |  6.66 |   12.66 |

## How did we achieve this?

Two core mechanisms produce these savings:

- Ultracache
- Task distribution with dynamic compute packing

**Ultracache.** Nx Cloud instruments CI executions to learn what each task reads and
writes, down to every single file. That is far more precise than a conservative declaration
of everything a task might read. Combined with splitting tests into individual targets, it
makes each test independently cacheable. This can lower p80 CI times by letting small changes
rerun only the tests they affect. As the repository grows, more precise caching can keep CI
costs tied to the scope of each change. [Watch the Ultracache walkthrough](https://x.com/victorsavkin/status/2128953155467526288)

**Task distribution with dynamic packing.** Nx Cloud learns how long each task takes and
what its CPU and RAM profile is. It understands critical paths and schedules work to
minimize wall-clock time. For instance, it can start the e2e tests that have to run one at a
time, then pack the rest of the VM with other tasks.

The core intuition is that you pay for VM minutes, not for how hard the VM works. As a
result, most CI executions either have low average CPU and RAM usage, often 20% of
capacity, or they run into out-of-memory errors and CPU throttling. That is what happens
when you set the parallelism flag by hand. You experiment with it until performance is
decent and CI is stable. As workspaces evolve, those settings often become outdated
and are lowered.

With Nx Cloud, you set nothing. It knows which tasks run in what order, which tasks
can coexist on the same agent, and how much each one consumes, so it assigns work
dynamically to keep VMs near capacity, which means fewer VM minutes.

This visualization illustrates traditional CI versus Nx Cloud:

![traditional](docs/images/traditional-ci.gif)

Nx Cloud:

![traditional](docs/images/nx-cloud.gif)

You can see the task allocation across all agents during a full rebuild:

![Example task allocation during a full rebuild. Each row is an agent and each
block is a task, packed end to end with almost no idle time.](docs/images/full-rebuild-agent-timeline.png)

The number of concurrent tasks changes based on capacity. Toward the end, fewer tasks run
concurrently because the remaining e2e tests must run serially on each worker.

Another reason Nx Cloud saves so much compute is that it knows
how much compute each CI execution will need. It can assess which tasks will be cache hits,
which will miss, and which will run. It uses this information to provision an appropriate number of
workers/VMs. This is an important insight: the number of VMs needed for a CI execution can differ
by 10x between small and large PRs. Assessing this and provisioning the right amount of compute
reduces waste and lowers costs.
