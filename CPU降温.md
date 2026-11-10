# CPU 降温记录（2026-11-10）

机器：2 × Xeon Platinum 8573C（208 线程，754 GB），RTX 4090 挂在 NUMA node 0。
跑本模型时 CPU 侧不是摆设：**`--kt-cpuinfer 104` 个专家线程在真实算 MXFP4 MoE**，
prefill 期间约 100 核满载。双路机器等于两份发热。

## 实测数据（持续负载，load ≈ 84–98）

| 配置 | pkg0 / pkg1 |
|---|---|
| 默认（全核睿频 ~3.0GHz，单核尖 4.2GHz） | 82°C / 78°C |
| **封顶 2.8GHz（当前生效）** | **79°C / 74°C** |
| 封顶 2.6GHz | 78–81°C / 73–76°C，无收益 |
| EPP balance_power | 噪声范围内，无收益 |

结论：**79/74°C 是物理地板**，由专家线程的计算量决定。再往下压频率就是纯性能税
（104 个 kt 线程在 decode 关键路径上，GHz 换 tok/s 一比一）。

## 当前生效的配置（全部重启持久）

**1. 全核 2.8GHz 封顶** — `/etc/systemd/system/cpu-cap.service`（system，enabled）。
要临时拿回睿频冲吞吐：

```bash
sudo systemctl disable --now cpu-cap.service
echo 4200000 | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_max_freq
```

**2. sglang 参数** — `~/.config/systemd/user/dsv41-serve.service`（user unit + linger，开机自起）：

```
SGLANG_EXTRA_ARGS="--scheduler-recv-interval 10"   # scheduler 每 10 个迭代才收一次请求
OMP_NUM_THREADS=16                                 # OpenMP 池；kt 的 104 线程不受影响
```

`serve.sh` 原来把 `OMP_NUM_THREADS` 硬编码成专家线程数（104），已改为可用环境覆盖
（不传参行为不变）。空闲自旋从 ~14–20 核降到 ~3 核。

## 监控一句话

```bash
paste <(cat /sys/class/thermal/thermal_zone*/type) <(cat /sys/class/thermal/thermal_zone*/temp) | awk '{print $1, $2/1000 "°C"}'; cut -d' ' -f1 /proc/loadavg
```

服务状态：`systemctl --user status dsv41-serve`；日志：`~/dsv41-kt/logs/dsv41-1017/current/server.log`。

英文版（含原理）：仓库 `docs/cpu-thermal.md`。
