<p align="center">
  <a href="Engineering%20Reference.md">English Engineering Reference</a> ·
  <a href="Engineering%20Reference%20%28%E4%B8%AD%E6%96%87%29.md">中文技术概况</a><br>
  <a href="https://github.com/JackieHe12345/Atelier-Studio/blob/main/README.md">English README</a> ·
  <a href="https://github.com/JackieHe12345/Atelier-Studio/blob/main/README%20%28%E4%B8%AD%E6%96%87%29.md">中文 README</a>
</p>

<a id="overview"></a>

# Atelier Studio 技术概况

**Studio V1.1.15** · macOS 13+ · Apple Silicon

在 Atelier Studio 里，同一份录音可以用三种方式播放。你可以按录音原有的格式直接听，也可以让电脑先计算出更密集的采样点，或者接入插件，听听处理后的效果。三种方式都要解决一个很具体的问题。**此刻，耳机里应该听到录音的哪一段？**

先看一个贯穿全文的单位。数字录音每隔一小段时间，就用一个数字记录每个声道的信号大小。这个数字叫**样本**。在立体声录音里，同一时刻的左、右两个样本合起来叫**一帧**。44.1 kHz 表示每秒有 44,100 帧，所以播放到第 10 秒时，程序已经经过了 441,000 帧。

| 工作区 | 用户的操作 | 代码要解决的问题 |
|---|---|---|
| [01　升频](#upsampling) | 将 44.1 kHz 转成 192 kHz | 每秒多算 147,900 帧，曲子仍然一样长 |
| [02　纯播放](#pure) | 把进度条从 10 秒拖到 30 秒 | 让播放器从新位置继续，避免进度条又跳回来 |
| [03　母带](#mastering) | 给歌曲加效果，再导出 | 补偿插件造成的延迟，保留开头和结尾 |
| [04　应用外壳](#shell) | 听歌时打开设置 | 让页面切换和音频设备的交接各自发生在合适的时候 |

想看具体实现，可以展开章末的流程图、代码和测试。桌面程序使用 C++17 和 JUCE，音频设备由 macOS 的 Core Audio 管理，数值计算用到 Accelerate，原生窗口事件通过 Objective-C++ 接入。文中的代码按实际调用顺序缩写，省略部分辅助函数和参数。每章另有一个标为“可运行”的独立示例。

第一次接触音频开发，可以随时查阅 [Audio/Audiophile 术语说明](https://github.com/JackieHe12345/Atelier-Studio/blob/main/Terms%20Used%20in%20Audio%20%28Audiophile%29%20Discussions%20%28%E4%B8%AD%E6%96%87%29.md) · [English audio glossary](https://github.com/JackieHe12345/Atelier-Studio/blob/main/Terms%20Used%20in%20Audio%20%28Audiophile%29%20Discussion.md)。

<a id="upsampling"></a>

## 01　升频与格式转换

### 一秒钟的录音多了 147,900 帧，为什么听起来还是一秒？

选择 192 kHz 输出时，播放设备每秒会取走 192,000 帧。如果直接把原有的 44,100 帧送过去，只够播约 0.23 秒。为了保持原来的速度和音高，程序要在这同一秒内按新的时间间隔重新计算 192,000 对左右声道的数值。这个过程叫**重采样**。这里采样率提高了，所以也叫**升频**。

**新的数值从哪里来？** 把第一帧编号为 0。输出编号 160 的时刻，换算回原录音是 `160 × 44,100 ÷ 192,000 = 36.75`。原文件里只有编号 36 和 37 的两帧，没有编号 36.75 的记录。程序会取这一时刻附近的一组样本，分别乘以不同的权重再相加。这个计算叫**插值**。菜单里的 Filter 决定参考多大范围，以及每个样本在计算中占多大权重。

**多核 CPU 怎样分工？** 假设这一批要算 1,024 帧，有 4 个任务。第一个负责编号 0 到 255，第二个负责 256 到 511，依此类推。每个任务都能读到完整的原录音，只往自己的位置写结果。即使第二个任务最先做完，声音的先后顺序也不会颠倒。

```cpp
// DSP.cpp · count 是这批的帧数，start 是它在整首歌中的起点。
parallelJobs(jobs, [&](int j) {
    const int begin = count * j / jobs;
    const int end = count * (j + 1) / jobs;
    for (int i = begin; i < end; ++i)
        interpolateStereo(start + i, left[i], right[i]);
});
// 全部任务结束后，再按播放顺序把左右声道交给测量程序。
if (rawSink) rawSink(left, right, count);
```

有些操作不能照这样拆开。比如将高精度结果写成整数，四舍五入会留下一点误差。启用误差反馈后，程序会用上一次的误差修正下一次的输入。第二个任务要算编号 256 的结果，就得知道编号 255 留下了什么。此时可以让左、右声道同时计算，同一个声道内仍然按时间顺序处理。第一章后半部分的 DSD 调制器也遵循这个顺序。

**怎样检查？** 用同一份录音、同一组滤波参数和相同的随机数起点，分别按整段和分块处理。在分块交界处比较对应的输出样本，就能查出定位偏了一帧，或反馈历史被意外清空等问题。

<details>
<summary><strong>流程图 · 采样位置与滤波器设计</strong></summary>

```mermaid
flowchart TD
    A["RenderOptions + file identity"] --> B["loadAudioForConversion"]
    B --> C["AudioData · L/R"]
    C --> D{"Output"}
    D -->|PCM| E["renderPcmStage · double"]
    E --> F["Raw meter / temporary PCM"]
    F --> G["finalizePcmStage · WAV"]
    E --> H["StreamSink · monitor"]
    D -->|DSD| I["renderDSD · interpolation + DSM"]
    I --> J["DSF"]
    I --> K["DsdWireSink · DoP"]
    I --> L["Decode actual bits"]
    L --> H
```

#### 1.1　先确定读到的是哪一版文件

在文件导入时做过一次峰值扫描，用户随后用另一版混音覆盖了同名文件。此时缓存里有一个数值完全合理、却属于另一首音频的峰值。`ProgramConversion.cpp` 把路径、设备号、inode、字节数以及精确到纳秒的修改与状态变化时间组成文件标识。任务开始时比较导入时记录的标识，解码与重新检测后再核对。

```cpp
// ProgramConversion.cpp · renderProgramFile
const auto id = fileIdentity(input);
if (id.isEmpty() || (expected.isNotEmpty() && expected != id))
    return fail("Input changed before conversion");

const bool directDsd = isDsdFile(input) && options.mode == Mode::PCM;
const bool writeFile = hasDestination && !auditionOnly && !sourceOnlyScan;

AudioData audio;
auto decode = [&] {
    if (!loadAudioForConversion(input, audio, options, error, &cancel, progress))
        return false;
    // 解码期间也可能有人覆盖了这个路径。
    return fileIdentity(input) == id && !audio.left.empty();
};
```

`ProgramCache` 在互斥锁内读取短小的测量记录。解码和卷积在锁外进行。这种标识适合识别常规文件替换，开销与音频时长无关。它没有逐字节比较内容。`AudioData` 将左右声道各放在一个 `std::vector<double>`，同时保留采样率、原始位深和 DSD 来源信息。按块处理的是后续计算，输入数组本身可能容纳整首曲目。

| 输入 → 输出 | 实际经过的路径 | 需要保留的区别 |
|---|---|---|
| PCM → PCM | 优先使用 `readPrecisionPcm`，再按格式选用 JUCE 读取器，进入 `renderPcmStage` | 同率只旁路插值，电平和位深仍可能变化 |
| PCM → DSD | `renderDSD` 直接以目标位时钟插值，再逐声道调制 | 每个目标时刻输出一个 bit |
| DSD → PCM | `readDirectDsd` 在原生位时钟滤波，直接生成目标 PCM | 此处已有目标时钟，后级无需再做同一次变频 |
| DSD → DSD | 常规 `loadAudio` 先重建为 176.4 kHz 监听表示，再经插值和新一轮调制 | 该入口的 float 样本再存进 double，原始位流不会原样保留 |

#### 1.2　目标第 160 帧在源文件的什么位置

从 0 开始编号。每前进一个输出帧，输入坐标就前进 44,100 / 192,000，即 147 / 640 帧。第 160 帧落在 36.75，第 640 帧恰好落在 147。由此得到两个独立的问题：从输入数组的哪里读，以及采用哪一组系数。

```cpp
// DSP.cpp · Kernel · 常规多相表
const int phases = outRate / std::gcd(inRate, outRate);
const int64_t t = int64_t(outputFrame) * inRate;
const int64_t base = t / outRate;
const int phase = int((t % outRate) / (outRate / phases));
const double* h = table.data() + size_t(phase) * taps;

// 输入两端已补齐，两个声道共用同一时刻的系数。
const auto first = pad + base - before;
vDSP_dotprD(left  + first, 1, h, 1, &l, vDSP_Length(taps));
vDSP_dotprD(right + first, 1, h, 1, &r, vDSP_Length(taps));
```

这里有 640 种小数位置。第 160 帧使用索引为 480 的系数行，因为 480 / 640 = 0.75。第 640 帧重新用第 0 行，输入窗口已向前移了 147 帧。每个工作单元从绝对帧号重新求位置，任意分块都得到相同坐标，无需从上一个任务接手浮点累加器。

**可运行 · Python 3**　这个例子只验证寻址。换一个互质比或把分块点移到 159，可以单独排查时间轴错误。

```python
from math import gcd

def position(frame, src=44100, dst=192000):
    base, remainder = divmod(frame * src, dst)
    return base, remainder // gcd(src, dst)

assert position(160) == (36, 480)
assert position(640) == (147, 0)
assert position(192000) == (44100, 0)
whole = [position(i) for i in range(1280)]
split = [position(i) for start, end in [(0, 159), (159, 1280)]
         for i in range(start, end)]
assert split == whole
```

#### 1.3　从 Filter 菜单到一行可用的系数

多相寻址代码还缺少 `h`。对同一时刻，附近多个样本共同决定结果。有限长度的 sinc 需要在两端收敛，线性相位分支使用 Kaiser 窗。`Studio` 系列共用 0.99 的带宽参数和 18 的窗参数。菜单把长度与相位留作可比较的变量。长度决定每次点积的工作量，相位决定响应能量怎样分布在时间轴上。

| `SelectionCatalog.h` 中的 ID | 菜单 | 建表时做什么 |
|---|---|---|
| 12 / 16 | Linear · Studio 4096 / 8192 | 从对称原型计算带分数偏移的窗函数 |
| 15 / 13 | Minimum · Studio 4096 / 8192 | 由对数幅频响应求实倒谱，构造因果响应 |
| 17 / 18 / 19 | Intermediate · Studio 8192 | 在展开后的相位上插值，权重为 0.25 / 0.50 / 0.75 |

最小相位分支先把幅值下限设为 `1e-15`，防止对零取对数。逆变换得到实倒谱后，保留零点和 Nyquist 项，将正时间部分加倍，负时间部分清零，再变换回频域、取复指数并逆变换。它给了中间相位设计第二个端点。

```cpp
// DSP.cpp · intermediateImpulse · 两组相位已经分别展开
for (size_t k = 0; k <= n / 2; ++k) {
    const double angle = (1.0 - mix) * lpPhase[k] + mix * mpPhase[k];
    mixed[k] = std::polar(std::abs(lp[k]), angle);
    if (k > 0 && k < n / 2)
        mixed[n - k] = std::conj(mixed[k]);
}
fft(mixed, true);
```

例如两个相角分别是 +179° 和 −179°，直接取平均会绕到 0°。先沿频率轴消除 ±2π 跳变，再混合相位，可以避免这种由表示方式带来的突变。0.50 表示两个相角各占一半。如果直接混合两份音频，反相分量会抵消，幅频响应也跟着改变。这里先借用线性原型的幅度，随后仍须验证有限长度截取后的实测响应。

```cpp
// Kernel · 一行对应一个分数位置
const double ratio = std::min(1.0, double(outRate) / inRate);
const double fc = 0.5 * profile.bandwidth * ratio;
const int taps = 2 * int(std::ceil(profile.taps / (2.0 * ratio)));
for (int p = 0; p < phases; ++p) {
    double* row = table.data() + size_t(p) * taps;
    double sum = 0;
    for (int j = 0; j < taps; ++j) {
        const double x = j - before - double(p) / phases;
        row[j] = evaluateImpulse(x, fc);  // 窗化 sinc 或原型插值
        sum += row[j];
    }
    if (!std::isfinite(sum) || std::abs(sum) < 0.01) throw InvalidKernel{};
    for (int j = 0; j < taps; ++j) row[j] /= sum;
}
```

把所有输入样本都设为 0.25，远离文件边界时输出应当一直是 0.25。将每行系数之和独立归一化到 1，正好满足这个测试。如果只对整张表归一化，某几行偏高、另几行偏低，常量也会被周期性调制。降采样时截止频率随 `ratio` 缩小，核按倒数延长并取偶数长度，以覆盖相应的时间跨度。

640 × 8192 × 8 字节正好是 **40 MiB**。`parallelRanges` 可分开生成各行。允许使用分数表的路径若超过 8192 相或 2²⁴ 个系数，则改用 256 行和相邻六个响应插值。跨过表头或表尾，还要同步平移输入窗口一帧。对最小和中间相位，`outputExtent` 会查找末端非零样本，保留可能延伸到名义时长之外的响应。精确的数字零可以缩短尾部，很轻的余音仍会保留。

</details>

<details>
<summary><strong>PCM 输出、电平与量化误差</strong></summary>

#### 1.4　为什么先保存 double，最后才写 24 bit

插值改变了采样时刻，输出峰值可能出现在原来两个样本之间。`renderPcmStage` 让同一块结果走三条路。临时文件保留双精度，`RawPcmSink` 接收用于测量的双精度指针，`StreamSink` 接收监听用的 float 副本。试听可以省去文件写入，在线导出还要等设备播完。

```cpp
// renderPCM · stage 分支，块容量为 16,384 帧
parallelJobs(jobs, [&](int j) {
    for (int i = count*j/jobs; i < count*(j+1)/jobs; ++i)
        interpolateStereo(start+i, L[i], R[i]);
});
// 到这里各分区已经完成，消费者看到的是原来的时间顺序。
if (out)     writeDoublePlanes(*out, L, R, count);
if (rawSink) rawSink(L, R, count);
if (sink && !sink(monitorCopy(start, L, R, count))) throw Cancelled{};
```

`PcmLevel.h` 的 PCM → PCM 规则用**源文件 True Peak** 选择增益。以非静音节目为例，峰值为 −0.20 dBTP 时，输入先减 0.35 dB。−0.80 dBTP 时前后均不改。恰好 −1.20 dBTP 时，在最终输出加 0.60 dB。上边界 −0.55 取严格大于，下边界 −1.20 包含等号。记录转换后的峰值有助于定位过载，但这个版本选择增益分支的依据仍是源峰值。

```cpp
// PcmLevel.h + ProgramConversion.cpp · 非静音 PCM 文件导出
const double preDb = sourceDb > -0.55 ? -0.55 - sourceDb : 0.0;
const double postDb = sourceDb <= -1.20 && rawPeak > 0 ? 0.60 : 0.0;
// preDb 已经作用于重采样输入。第二遍仅用 postDb。
const double finalSample = storedDouble * std::pow(10.0, postDb/20.0);
```

临时文件增加了一次磁盘往返，换来两个好处。最终电平确定后无需再做一次长卷积，也无需先量化再调整增益。代价可以直接估算：192 kHz 双声道每秒 `192000 × 2 × 8` 字节，五分钟约 **879 MiB**。监听拿到的信号位于最后的增益和量化之前，比较试听与文件时要选对测量点。

#### 1.5　量化器怎样记住前一个样本

24 bit 有符号 PCM 的码值范围是 −8,388,608 到 +8,388,607。浮点的 +1.0 乘以 2²³，恰好比最大正码高一格。`PcmQuantizer` 把这个特例同真正的超范围输入分开处理。调用者可允许正端点舍入，非有限值和其他越界仍会设置削波标记。32 bit IEEE 浮点输出走浮点写入分支。

| 菜单 | 量化前加入什么 | 跨样本保留什么 |
|---|---|---|
| None | 无 | 无误差反馈 |
| TPDF | 两次中心均匀随机数之和 | 随机数序列的位置 |
| NS16 / Adaptive (TPDF) | TPDF 和 16 阶误差反馈 | 分声道的随机状态、误差历史及与目标采样率最接近的系数表 |
| NS1 / No dither | 上一次误差的相反数 | 每声道一项有效误差 |

```cpp
// PcmQuantizer::process · 以一个量化步长为单位
double feedback = 0.0;
for (int k = 0; k < order; ++k)
    feedback += coeff[k] * errors[ch][k];
const double u = sample * scale + feedback;
double code = __builtin_roundeven(u + noise);
code = checkAndLimit(code, sample, scale, clipped);
if (order > 0) {
    for (int k = order - 1; k > 0; --k) errors[ch][k] = errors[ch][k-1];
    errors[ch][0] = code - u;   // 反馈相对于加随机量之前的值
}
```

显式的 ties-to-even 舍入可以隔离上游插件更改舍入方向的影响。Adaptive 在构造量化器时根据输出采样率挑选系数，音乐内容并不触发实时训练。把量化器放在块循环外，才不会每 16,384 帧重播一次相同的随机序列。后面母带的 `PcmWriter` 也使用这个类。

</details>

<details>
<summary><strong>DSD256 与九阶调制器设计</strong></summary>

#### 1.6　把目标改成 DSD256，哪些代码还能复用

文件标识、解码、源峰值分析和插值核都还用得上。`renderProgramFile` 为有非零源峰值的 DSD 输出计算 `−1.10 − sourceDb` 的前置增益。目标时钟变为每声道每秒 **11,289,600** 个决策。`renderDSD` 检查插值后峰值，再以 0.5 倍幅度驱动调制器，建立 PCM 0 dBFS 对应 50% 调制的约定。

```cpp
// DSP.cpp · renderDSD · 两个 DSM 的生命周期覆盖整首曲目
DSM leftMod(rate, leftSeed, profile), rightMod(rate, rightSeed, profile);
for (int64_t start = 0; start < frames; start += 32768) {
    const int n = int(std::min<int64_t>(32768, frames-start));
    interpolateInParallel(start, n, drive);
    checkDrivePeak(drive, n);
    parallelJobs(2, [&](int ch) {
        auto& mod = ch ? rightMod : leftMod;
        clearBytes(bytes[ch]);
        for (int i = 0; i < n; ++i) {
            const unsigned bit = mod.tick(0.5 * drive[ch][i]);
            bytes[ch][i/8] |= bit << (i%8);   // DSF 低位在先
        }
    });
    deliver(bytes, start, n);
}
```

每声道 32,768 个决策刚好装进 4,096 字节。插值可以沿时间轴拆任务，因为每个位置直接访问已知源数据。调制只能在这里分左右声道并行，因为右移一个时刻就需要上一拍留下的误差。若把整首歌切成独立调制的小段，块首的反馈状态会反复归零。

#### 1.7　DSD9 的设计与运行分开在哪一步

`DsdProfiles.h` 与 `SelectionCatalog.h` 共同决定用户能选什么。DSD5 / Headroom、DSD7 / Audio Precision 可用于 64、128 和 256 倍，DSD9 / Ultra 256 仅用于 256 倍。固定一组极点和零点后，改变采样率会改变它们对应的实际频率。因此九阶设计与 11.2896 MHz 位时钟绑定。

**离线设计 · Python、NumPy、SciPy**　先把量化误差看成一个输入，描述这份误差如何到达输出的函数叫 NTF。七个零点利用 Legendre 节点分布在音频带，额外一对共轭零点落在约 ±92.696 kHz。优化同时考虑 20 Hz–20 kHz 和 20–100 kHz 两段的归一化误差功率，并约束全带峰值和极点半径。只优化音频带容易把代价推到更高频率。

```python
# design_dsd9_v103.py · 由已选参数生成分节系数
nodes, _ = np.polynomial.legendre.leggauss(7)
audio = np.exp(2j * np.pi * nodes * 20000 / fs)
extra = np.exp(2j * np.pi * np.array([-fz, fz]) / fs)
sos = zpk2sos(np.r_[audio, extra], poles, 1, pairing="nearest")
_, response = sosfreqz(sos, worN=grid, fs=fs)
assert len(poles) == 9 and max(abs(poles)) <= 0.985000001
assert max(abs(response)) < 1.33002
```

开发时用受约束的 SLSQP 搜索参数。复现脚本读取已选参数，生成 `DsdNineUltra.h` 并逐字比较系数。本次运行在 1,048,577 个频点上得到 NTF 峰值 **1.330007486**，最大极点半径 **0.985**。这两项验证线性模型和系数生成的一致性。1-bit 判决具有非线性，运行时还要独立处理过载。

**逐位执行 · C++17**　一个一阶节与四个二阶节合起来是九阶。五个节可以复用同一套更新逻辑，一阶节不用的二次项为零。每拍先读取所有节的旧状态，完成唯一一次 1-bit 判决，再把误差依次传给各节。次序决定了这一拍用到的是旧反馈还是刚写入的新值。

```cpp
// DsdModulator.h · DSM::tickNinth · 单声道的一拍
double feedback = 0;
for (const auto& s : state) feedback += s.z1;
const double u = x + feedback;
const double y = u + smallDither() >= 0 ? 1.0 : -1.0;
double e = y - u;
for (size_t k = 0; k < state.size(); ++k) {
    auto& s = state[k];
    const auto& c = sections[k];
    const double old = s.z1;
    s.z1 = s.z2 + (c.b1 - c.a1)*e - c.a1*old;
    s.z2 =        (c.b2 - c.a2)*e - c.a2*old;
    if (!std::isfinite(s.z1) || !std::isfinite(s.z2) ||
        std::abs(s.z1) > 32 || std::abs(s.z2) > 32)
        throw ModulatorOverload{};
    e += old;    // 下一节接收这一节的输出
}
return y > 0;
```

这里的微小扰动作用在二元判决上，和 PCM 菜单中的 TPDF 选项分开。五阶分支保存五项递推状态，七阶分支使用四个节。它们共有 `tick` 接口，因此外侧的打包、取消、进度和监听逻辑无需知道阶数。

</details>

<details>
<summary><strong>DSD 重建、DoP 打包与文件提交</strong></summary>

#### 1.8　反向路径与交付边界

换成 DSD 输入、192 kHz PCM 输出，问题就变成如何抑制超声噪声，再在较稀疏的时间点取样。`DirectDsdPcm.inc` 的直接重建入口支持 DSD64、128、256。它将截止频率限制为 `min(40000, 0.5 × 目标采样率 × 带宽因子)`。192 kHz 时上限是 40 kHz，44.1 kHz 且带宽因子 0.99 时是 21,829.5 Hz。

```cpp
// DirectDsdDecoder::transform · 左声道放实部，右声道放虚部
auto filtered = inverseFFT(fft(stereoBlock) * kernelSpectrum);
scaleByInverseSize(filtered);
addSavedOverlap(filtered, previousTail);
saveSecondHalf(filtered, previousTail);
for (int64_t q = outputFrames; q < total; ++q) {
    const int64_t t = q * nativeRate;
    const auto at = t / targetRate + delay - written;
    if (at + 6 >= hop) break;   // 右侧邻点不够，留给下一块
    emit(interpolate12(at, t % targetRate));
}
```

实系数卷积对实部和虚部分别生效，左右声道可以合用一次复数 FFT。上一块后半段叠加到当前块前半段，另存 11 个历史值，供 −5 到 +6 的十二点分数延迟插值跨边界使用。此入口按 `profile.minimum` 区分最小相位与对称核，不能把 1.3 中 PCM 专用的中间相位运算直接套到这里。

**DoP 输出**

每 16 个 DSD 位装进一个 DoP 载波帧的一个声道。DSD256 因而要求 705.6 kHz 载波。`DopPacking.h` 将 DSF 的低位在先顺序翻转，按绝对帧号交替写入 0x05 和 0xFA，末帧缺位用空闲模式补齐。也可以将实际产生的位流解码为 176.4 kHz 的监听信号。两者分别由 `DsdWireSink` 和 `StreamSink` 接收。

**在线文件提交**

在线 PCM 导出还差最后一步。`ClockedOutput` 分开统计已生成、已播放和已计量的帧。生产结束后，`waitForPlayback` 等待音频队列排空、设备尾部时间过去、计量线程追上进度。成功后 `finalizeProgramOutput` 才处理暂存的 double 文件。播放被中断或用户取消时，目标文件不会被这次未完成的在线转换替换。

**验证入口**　`pcm_level_dec15.cpp` 检查阈值两侧，`design_dsd9_v103.py` 检查系数复现。还可以把单个脉冲放在分块点前后，分别比较首个非零位置、末尾响应和固定种子下的量化结果。

</details>

[下一章 · 02 纯播放](#pure)

<a id="pure"></a>

## 02　纯播放

### 把进度条从 10 秒拖到 30 秒，播放器怎样跟上？

先看没有人拖动进度条时，音乐是怎么连续播放的。电脑的音频系统 Core Audio 每隔几毫秒就调用一次播放器提供的函数，请它填好下一小段音频。这个函数叫**音频回调**。假设设备每次要 256 帧，在 44.1 kHz 下，这一小段只够播 `256 ÷ 44,100 ≈ 5.8` 毫秒。上一段播完之前，下一段就得准备好，否则可能听到短暂的断音。

Atelier Studio 把准备工作交给独立运行的播放程序 `JhPurePlayer`。它先确认设备需要怎样的数据，再把整首曲目解码，按照设备要求的顺序排好。这样可能要多等一会儿才能开始播放，也需要额外的存储空间。换来的好处是，设备要下一段音乐时，回调可以直接复制准备好的数据，无需临时解码文件，也不用等界面刷新。

**从哪里开始复制？** 播放程序记着一个数字，表示下一次该从哪一帧开始读。代码里把这个数字叫作**游标**。进度条用分秒显示位置，游标用帧数表示位置。两者可以按采样率换算。

| 发生了什么 | 下一次从哪里读 |
|---|---|
| 已播到 10 秒 | 编号 441,000，即 10 × 44,100 |
| 正常取走 256 帧 | 编号 441,256，约为 10.006 秒 |
| 用户把进度条拖到 30 秒 | 编号 1,323,000，即 30 × 44,100 |

**如果拖动进度条和设备取数恰好同时发生呢？** 假设回调刚读到 441,000，算好下一次要从 441,256 开始。就在它写回这个数字之前，用户跳到了 30 秒，播放程序已经把游标改成 1,323,000。如果回调这时照旧写入 441,256，刚才的跳转就会被覆盖。你就会听到原来那一段继续播放。

程序给这次写入加了一个条件，**只有位置仍是刚才读到的值，才能向前推进**。检查和写入合在一个不可分开的操作里，编程中称为“原子比较交换”。如果位置已经变了，回调就从新位置重新计算。

```cpp
// PureCursor.h · 以普通 PCM 播放为例，单位都是帧。
auto first = cursor.load(std::memory_order_relaxed);
int64_t take;
do {
    // 曲末可能只剩两帧，不能读到文件之外。
    take = std::min<int64_t>(requested, frames - first);
    // 若位置已改变，first 会收到新位置，循环重新计算 take。
} while (!cursor.compare_exchange_weak(first, first + take,
                                       std::memory_order_relaxed));

// 位置确认后再复制。stride 表示一帧占用多少字节。
if (take > 0)
    std::memcpy(dst, samples + first * stride, take * stride);
if (take < requested)
    silence(dst + take * stride, requested - take);
```

在上面的例子里，重试后会从 1,323,000 开始取 256 帧，下一次从 1,323,256 继续。还有另一种顺序。如果回调已经确认了这一批数据，用户才拖动进度条，这一小段仍可能播完。跳转会从下一批生效，已经交给设备的声音无法撤回。

### 最后一小段不够填满缓冲区，怎么办？

用一段在本地验证过的测试数据就能看清楚。它只有 125 帧，从 0 编到 124。跳到编号 123 时，剩下的只有 123 和 124 两帧。设备这次要求填满 9 个位置。播放器应该把最后两帧都送出去，再把剩下的 7 个位置写成静音。这样既保留曲尾，也避免把缓冲区上次留下的声音再播一遍。

| 设备这次要的 9 个位置 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| 实际写入 | 帧 123 | 帧 124 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

这就是代码最后两行调用 `silence` 的原因。PCM 是用一串数字逐次记录信号大小的常见音频格式，普通有符号 PCM 中的 0 表示静音。还有一种传输方式叫 DoP，它把 DSD 音乐数据放进 PCM 格式的帧里。设备靠两种轮流出现的标记识别这些帧。即使音乐结束了，在设备停止取数之前，播放器也要继续发送带正确标记的空闲帧。具体的字节排列和跳转测试放在下面的第 2.6 节。

<details>
<summary><strong>流程图 · 进程通信与设备格式协商</strong></summary>

```mermaid
sequenceDiagram
    participant UI as PurePlayerPanel
    participant P as JhPurePlayer
    participant W as Loader
    participant D as Core Audio
    UI->>P: play(file, uid, policy)
    P->>W: prepare(pending)
    W->>D: configure and read back
    D-->>W: client layout + physical format
    W->>W: admit, decode, pack, seal
    W-->>P: loadFinished + wake
    P->>P: pending to active
    P->>D: start IOProc
    loop Device clock
        D->>P: request N frames
        P-->>D: cursor.fill
    end
    P-->>UI: state / ended / error
```

#### 2.1　跨进程传递的是一条播放请求

CMake 将 `PurePlayer.cpp` 单独构建为 `JhPurePlayer`，再复制到应用包的 `Contents/Helpers`。主程序用 `socketpair` 创建本地双向连接，`posix_spawn` 把子进程的标准输入和输出接到同一端。另一端发送逐行 JSON，接收状态和缩略波形。完整的音频缓冲区留在子进程，窗口刷新不参与逐块传输。

```cpp
// PurePlayerClient.h · reader 线程
while (readMore(fd, pending)) {
    // 一次 read 可能只收到半行，也可能含有多条完整消息。
    for (;;) {
        const auto end = pending.find('\n');
        if (end == std::string::npos) break;
        auto item = parseUtf8Json(pending.data(), end);
        pending.erase(0, end+1);
        if (item.isObject())
            juce::MessageManager::callAsync([callback,item] { callback(item); });
    }
}
postDisconnected();
```

发送侧按实际写入的字节数移动指针，遇到 `EINTR` 重试。接收侧先按字节拼接，再解析一整行 UTF-8。即使中文文件名在多字节字符中间被切开，也不会提前解码半个字符。`callAsync` 把界面更新交回 JUCE 消息线程。

带文件名的 `play` 启动装载过程。单独的 `play` 恢复已准备好的曲目。`pause` 停止 I/O，保留位置与映像。`stop` 取消装载、等待线程退出、关闭设备并释放映像。两种停止操作对下一次按播放键的成本有直接影响。

#### 2.2　先确定能播放什么，再决定怎样装进内存

`inspectSource` 读出源格式、帧数和有效位深。原速 PCM 要求设备接受原时钟。若用户允许自动降采样，程序会结合设备能力与上限选用兼容路径。对于 DSD，设备声明支持 176.4 kHz PCM 只能证明载波速率可能够用。DoP 还需要用户确认或已识别的设备配置，以及合格的整数流。

```cpp
// PurePlayer.cpp · prepare · 以 DSD 输入为例
const bool confirmed = dopSetting > 0 ||
    (dopSetting == -1 && dop::recognized(deviceID(uid)));
if (!confirmed && !adaptive) return rejectUnconfirmedDop();
if (!adaptive && dopSetting > 0 && sourceMultiple > dopSetting)
    return rejectRateAboveCeiling();

const bool nativeDop = outputIsDop && sameNominalRate(sourceRate, outputRate);
if (nativeDop)          loadDopPayload();
else if (outputIsDop)   reconstructAndRemodulate();
else                    reconstructPcm();
```

上例压缩了策略选择，实际装载发生在设备确认和内存检查之后。`PureMedia.h` 将原生 DoP、降低 DSD 倍率、DSD 转 PCM、原速 PCM 和 PCM 降采样分开处理。前两章都涉及 DSD，区别在于这里原生 DoP 只重排已有位流。若启用了转换，状态消息中的 `sourceMode`、`outputMode`、`outputDsd` 和 `converted` 可以说明最后走了哪条路。

#### 2.3　Core Audio 需要核对两份格式

应用把数据写进 **client / virtual format** 指定的布局，驱动对设备使用 **physical format**。一份 24 bit 的源文件可以装进 32 bit 的容器。若每声道占四字节，立体声每帧就是八字节。只看“24 bit”就分配六字节，会从第二帧开始读错位置。

| 用户设置 | 纯播放进程执行什么 | 怎样确认 |
|---|---|---|
| Core Audio Hog Mode | 请求设备的进程所有权 | 读取 Hog PID，核对当前进程 |
| Exclusive | 将独占作为当前播放策略，进入同一条 `acquireHog` 路径 | 检查所有权，再核对实际时钟、格式和缓冲大小。格式协商也用于共享播放 |
| Non-mixable | 限制候选物理流，要求 `kAudioFormatFlagIsNonMixable` | 读回物理流标志。即使已持有 Hog，缺少该标志仍会失败 |

```cpp
// PureDevice.h · Device::configure + PurePlayer.cpp · prepare
if (exclusive || hogLock || nonmixableRequested || isDop)
    acquireHog();
selectInteger(rate, isDop, sourceBits, floatingSource, nonmixableRequested);
// 普通 PCM 还可比较支持精度的浮点格式。
if (!readFormats() || !pcmLayout(client) ||
    !sameNominalRate(client.mSampleRate, rate) ||
    !sameNominalRate(physical.mSampleRate, rate))
    throw FormatMismatch{};
if (nonmixableRequested &&
    !(physical.mFormatFlags & kAudioFormatFlagIsNonMixable))
    throw NoNonMixableStream{};
```

候选排序先看两端有几处损失源精度，再比较物理与客户端表示的偏好顺序。一个常见结果是优先选择能保留精度的较宽容器。这解释了为什么“有所有权”和“拿到指定格式”必须分别检查。具体到纯播放后端，Hog 与 Exclusive 共享系统所有权机制。把它们描述为两把可以叠加的系统锁会误导调用者。

</details>

<details>
<summary><strong>整轨缓存、内存预算与线程交接</strong></summary>

#### 2.4　整轨缓存需要多少 RAM

以五分钟 44.1 kHz、每帧八字节为例，最终映像需要 `300 × 44100 × 8 = 105,840,000` 字节，约 100.94 MiB。文件在磁盘上的压缩大小对此没有决定作用。若需要重建 DSD，还要单独估算双声道 double 工作区，并预留 32 MiB 转换空间。

```cpp
// PureMemoryBudget.h · 单位从页切换到字节
const auto capacity = s.installed / s.page;
const auto free = std::min(capacity, s.freePages);
const auto file = s.filePages - std::min(s.filePages, s.speculativePages);
const auto reclaim = s.underPressure ? 0 : std::min(s.inactivePages, file)/2;
const auto available = (free + std::min(capacity-free, reclaim)) * s.page;
const auto reserve = std::clamp<uint64_t>(available/4, 128*mib, 1024*mib);
const auto usable = available - std::min(available, reserve);
```

Mach 的空闲页已计入 speculative pages。重复相加会凭空多出可用空间。内存压力正常时只计入受限估值的一半，压力异常或无法确认时放弃这部分。最后一行避免无符号减法下溢。`imageSize` 还在乘法前检查 `frames > UINT64_MAX / stride`，并检查页对齐时的加法。

```cpp
// PureMedia.h · 从可写装载区变为只读播放映像
if (memoryCache) {
    mapAnonymousPrivate(bytes);
} else {
    mapPreallocatedTemporaryFile(bytes);
}
decodeAndPackIntoImage(destination);
if (memoryCache) {
    touchEveryPage(cancel);
    locked = mlock(address, length) == 0;
    if (!locked) lockErrno = errno;
}
if (mprotect(address, length, PROT_READ) != 0) throw ProtectionFailed{};
```

打开 RAM 缓存时，预装载过程承担解码、打包和触页成本，播放时减少对磁盘供数时机的依赖。`mlock` 成功才表示页面已锁定，失败时保留 `lockError`。关闭缓存时，程序通过 `mkstemp`、`unlink`、预分配和共享映射建立磁盘支持的映像。两种方式向游标提供相同接口，磁盘映射仍可能触发缺页。

#### 2.5　从装载线程交给设备回调

`Prepared` 将源信息、`Track`、`Device` 和 `Cursor` 放在同一对象中。游标持有映像地址，设备持有回调上下文。把它们一起移交，可以明确谁负责保证指针在最后一次回调之前仍然有效。

```cpp
// 装载线程 · 成功时才发布完整对象，异常另存为 loadError
auto p = std::make_unique<Prepared>();
prepare(*p, args, cancel);
pending = std::move(p);
loadFinished.store(true, std::memory_order_release);
signal.wake();

// Player::notifications · 成功分支
if (loadFinished.exchange(false, std::memory_order_acq_rel)) {
    loader.join();
    if (loadError.isNotEmpty()) return reportFailure();
    active = std::move(pending);
    seekTo(pendingSeek);
    startOrWaitForClock();
}
```

若开启换采样率等待且硬件时钟发生变化，播放器先发 `prepared`，在控制循环中等待约一秒再启动。这里的等待发生在设备开始索取样本之前。开始后，`Cursor::fill` 以设备帧为单位领取连续区间。

```cpp
// PureCursor.h · 省略 DoP 前导、标记修复及末尾排空
auto first = cursor.load(std::memory_order_relaxed);
int64_t take;
do {
    take = std::min<int64_t>(requested, frames-first);
} while (!cursor.compare_exchange_weak(first, first+take,
                                       std::memory_order_relaxed));
if (take > 0)
    std::memcpy(dst, samples + size_t(first)*stride, size_t(take)*stride);
fillRemainderWithIdle(dst + size_t(take)*stride, requested-take);
```

这里有两个容易混淆的保证。`std::atomic` 让不同线程可以安全地读写一个帧编号。即便每次读和写都各自是原子操作，在两者之间仍可能插入一次跳转。因此要用 `compare_exchange_weak` 把“检查旧位置”和“更新新位置”合并。调用失败时，C++ 会把当前值写回 `first`。它也允许偶发的无条件失败，所以代码需要循环重试。

`memory_order_relaxed` 只用于这个帧编号。它不负责保证音频数据已经装载完毕。上面的 `loadFinished` 负责通知控制线程装载完成，控制线程接收结果后再启动设备。释放映像前还要先停掉设备回调。否则，即使帧编号正确，复制时也可能读到已被释放的内存。

</details>

<details>
<summary><strong>跳转、DoP 标记与结束通知</strong></summary>

#### 2.6　跳转后仍要维持 DoP 标记的节奏

DoP 是 DSD over PCM 的缩写。每个声道的一个载波字里有 16 位音乐数据，另有 8 位识别标记。接收端根据 0x05、0xFA、0x05、0xFA 这样的顺序识别持续的 DSD 传输。音乐的位置可以跳，设备观察到的标记顺序却必须连续。

假设设备刚收到标记 0x05，接下来期待 0xFA。用户恰好跳到文件中另一个带 0x05 的位置。直接复制会连续发送两次相同标记。`Cursor` 用两个已按目标格式编码的空闲帧求异或差值，得到只改变标记和相关符号扩展位的掩码。

```cpp
// first 描述源位置，phase 描述线路下一帧，两者可能不同。
if ((first & 1) != phase)
    for (size_t i = 0; i < copied; ++i)
        for (size_t b = 0; b < stride; ++b)
            dst[i*stride+b] ^= flip[b];
phase ^= unsigned(copied & 1);
```

设备启动时先发 32 个 DoP 空闲帧。PCM 末块不足时补零，DoP 则继续交替发送带空闲载荷的帧。`drainFrames` 计满后只通知一次结束。控制循环还会复查游标，避免在末端刚好发生回跳时错误释放曲目。

**可运行 · C++17**　下面把设备跳转简化为单声道的 24-in-32 小端载波字。第一个断言检查目标设备要求的标记与符号扩展，第二个断言检查音乐位，最后验证再翻转一次可以取回原字。

```cpp
#include <cstdint>
int main() {
    constexpr std::uint32_t evenIdle = 0x00056969u;
    constexpr std::uint32_t oddIdle  = 0xfffa6969u;
    constexpr auto flip = evenIdle ^ oddIdle;
    constexpr std::uint32_t source = 0x00051234u;
    constexpr auto wire = source ^ flip;
    static_assert((wire >> 16) == 0xfffau);
    static_assert((wire & 0xffffu) == (source & 0xffffu));
    static_assert((wire ^ flip) == source);
}
```

**异常路径与实测**　设备属性变化先触发失败通知。控制线程停止 I/O，再关闭设备、释放映像。恢复旧时钟前要检查当前所有权以及时钟是否仍等于本次请求值，避免覆盖外部的新设置。`pure_cursor.cpp` 实测了连续 37 帧和 49 帧请求、尾块补齐、单次结束及跨相位跳转。`pure_memory_budget.cpp` 覆盖恰好可装入、多一帧跨页、内存压力和溢出。

</details>

[下一章 · 03 母带处理与插件宿主](#mastering)

<a id="mastering"></a>

## 03　母带处理与插件宿主

### 第一声鼓点为什么可能出现在错误的位置？

母带处理是歌曲发布前对完整录音做的最后一轮调整。比如想控制突然过响的鼓点，可以插入一个限制器插件。某些限制器要先看到接下来几毫秒的声音，才能及时降低音量。为此，它们需要暂时留住一小段音频。声音从插件出来时，就比进入时晚了一点。

假设录音从第一帧就有鼓声，音频依次经过两个插件，分别延迟 128 帧和 1,536 帧。合计 1,664 帧，在 44.1 kHz 下约为 37.7 毫秒。**如果从插件输出的第一帧开始保存，整首歌就会向后挪 37.7 毫秒。** 若仍在原来的结束时间停止写入，最后 37.7 毫秒也会丢掉。

Atelier Studio 先查询每个已启用插件报告的延迟。导出时，它让插件正常工作，跳过开头还没有对应到原曲的 1,664 帧，等第一声鼓点到达再写入 WAV 文件。读完整首原曲后，程序继续向插件送入静音，让仍留在插件里的最后一段音乐也能出来。

程序一次最多处理 1,024 帧。第一批全部跳过后，还差 `1,664 − 1,024 = 640` 帧才到第一声鼓点。因此，第二批的最后 384 帧才是要保存的音乐。

| 插件送回的音频 | 本批收到 | 跳过 | 写入文件 |
|---|---:|---:|---:|
| 第一批 | 1,024 | 1,024 | 0 |
| 第二批 | 1,024 | 640 | 384 |
| 第三批 | 1,024 | 0 | 1,024 |

```cpp
// Engine::exportMaster · raw 统计插件送回多少帧，written 统计文件里已有多少帧。
const auto skip = std::clamp<int64_t>(delay - raw, 0, n);
const auto take = std::min<int64_t>(n - skip, frames - written);
if (take > 0) {
    // 左右声道都从本批第一帧有效的音乐开始写。
    check(writer.append(L + skip, R + skip, int(take)));
    written += take;
}
raw += n;
```

**试听时也需要对齐。** 点击 Bypass（旁通）可以暂时听原声，比较插件处理前后的效果。如果切换时原声比处理后的声音早 37.7 毫秒，听起来就像节奏跳了一下。程序会让原声也等待相同的时间，再平滑地切换。这样比较的是同一个鼓点。若插件在导出中途改变了延迟，原有计算随即失效。程序会停止本次导出，保留已有的目标文件。

**怎样检查？** 在测试录音的开头和结尾各放一个很短的脉冲，让它经过只增加延迟的插件。导出后，既要检查文件总长度，也要确认两个脉冲还在各自原来的位置。

<details>
<summary><strong>流程图 · 插件精度、延迟补偿与旁通</strong></summary>

```mermaid
flowchart LR
    A["Source"] --> B["fill"]
    B --> C["Slot 1"]
    C --> D["Slot 2"]
    D --> E["Processed double block"]
    E --> F["Monitor and meters"]
    E --> G["Offline writer"]
    E --> H["Online capture FIFO"]
    H --> I["Writer thread"]
    G --> J["Temporary WAV"]
    I --> J
```

#### 3.1　每个插槽负责处理自己的精度与资源

母带源由 `loadMasterAudio` 进入。DSD 在这个入口以双精度重建，和第一章普通 DSD 导入使用的监听表示有所区别。`Engine::Impl::fill` 在源时钟与处理时钟相同时按整数位置拷贝，块首、块尾超出文件的部分清零。插件通过 `AudioPlayHead` 获得块起点的样本位置与秒数。

一个 `Slot` 既可以持有 AU / VST3 实例，也可以执行 Trim 或硬件收发。宿主先设置离线标志和精度，告知采样率与块容量，调用 `prepareToPlay`，再读延迟。这样可以捕获插件在得知采样率之后才确定的延迟。

```cpp
// Engine.cpp · Slot::prepare · 原生插件路径
using Processor = juce::AudioProcessor;
plugin->setNonRealtime(offline);
plugin->setProcessingPrecision(plugin->supportsDoublePrecisionProcessing()
    ? Processor::doublePrecision : Processor::singlePrecision);
plugin->setRateAndBufferSizeDetails(rate, blockCapacity);
plugin->prepareToPlay(rate, blockCapacity);
latency = juce::jlimit(0, 16777216, plugin->getLatencySamples());
const int channels = std::max({2, plugin->getTotalNumInputChannels(),
                               plugin->getTotalNumOutputChannels()});
single.setSize(channels, blockCapacity);
dry.setSize(2, blockCapacity);
delay.setSize(2, std::max(1, latency));
delay.clear();
```

这里的容量是可处理的最大块，实际传给插件的视图只覆盖本次的 `n` 帧。若最后只剩 23 帧，插件就只能处理 23 帧。多余的辅助通道清零，防止复用缓冲区时把上一次调用的数据送进当前块。

```cpp
// Slot::process · 省略多总线 double 视图的展开
if (!enabled) return;
midi.clear();
if (plugin->getTotalNumInputChannels() == 0) data.clear(0, n);
if (plugin->isUsingDoublePrecision()) {
    auto view = makeDoubleView(data, multiBus, n);
    plugin->processBlock(view, midi);
    copyStereoBackIfNeeded(view, data, n);
} else {
    for (int ch = 0; ch < 2; ++ch)
        vDSP_vdpsp(data.getReadPointer(ch), 1, single.getWritePointer(ch), 1, n);
    for (int ch = 2; ch < single.getNumChannels(); ++ch) single.clear(ch, 0, n);
    juce::AudioBuffer<float> view(single.getArrayOfWritePointers(),
                                  single.getNumChannels(), n);
    plugin->processBlock(view, midi);
    for (int ch = 0; ch < 2; ++ch)
        vDSP_vspdp(single.getReadPointer(ch), 1, data.getWritePointer(ch), 1, n);
}
```

只有单精度插件的局部边界需要转换。把 float 扩回 double 能让后面的累加、增益和计量继续用双精度，先前舍掉的有效位无法恢复。`prepare` 期间预分配临时区，避免让宿主在每次单精度调用前重新创建整块存储。

**回调的并发边界**　`Engine::Impl` 的母带回调要访问可编辑的插件链。它先尝试取得 `transportGate`，普通监听拿不到时做过渡并返回，随后正常处理路径还会取得引擎锁。每个启用插件在处理前都重新核对延迟。若延迟突然变化，宿主清空当前块并标记 `latencyMismatch`。这条路径和第二章的纯播放内存复制路径有不同的锁与时限风险，排查时应单独测量插件耗时和锁等待。

#### 3.2　旁通时为什么干声也要排队

设第一个插槽的输入为 `x[n]`，插件报告延迟 `L`。未经处理的干声必须取 `x[n−L]`，才能与此刻的湿声属于同一时刻。否则在切换中间，即使插件只引入延迟，两份错开的相同信号也会出现梳状滤波。

```cpp
// Slot::process · 进入插件之前保存对齐的干声，L > 0
const int held = std::min(n, L);
const int readFirst = std::min(held, L-pos);
const int writeAt = (pos+n-held) % L;
const int writeFirst = std::min(held, L-writeAt);
for (int c = 0; c < 2; ++c) {
    dry.copyFrom(c, 0,         delay, c, pos, readFirst);
    dry.copyFrom(c, readFirst, delay, c, 0,   held-readFirst);
    dry.copyFrom(c, held,      data,  c, 0,   n-held);
    delay.copyFrom(c, writeAt, data,  c, n-held, writeFirst);
    delay.copyFrom(c, 0,       data,  c, n-held+writeFirst, held-writeFirst);
}
pos = (pos+n) % L;
```

把延迟缩小到 3 帧，输入块取 8 帧，能直接看清第三次 `copyFrom` 为什么存在。历史只提供 3 帧，接下来的 5 帧直接来自本块开头。环形缓冲只需记住最后 3 帧。逐样本访问也能得到同样结果，分段复制则把绕回判断移出了逐样本循环。

```text
history       a b c
input               0 1 2 3 4 5 6 7
aligned dry   a b c 0 1 2 3 4
next history                  5 6 7
```

```cpp
// 插件处理完成后，blend 表示干声占比。
const double target = (bypass || forcedBypass) ? 1.0 : 0.0;
const double step = 1.0 / std::max(1.0, rate * 0.010);
for (int i = 0; i < n; ++i) {
    blend += std::clamp(target-blend, -step, step);
    for (int ch = 0; ch < 2; ++ch)
        out[ch][i] = (1.0-blend)*wet[ch][i] + blend*dry[ch][i];
}
```

以 48 kHz 为例，完整过渡约 480 帧。一个 128 帧的块装不完，`blend` 必须跨块保留。左右声道共用同一个步进值。Trim 增益也有约 10 ms 平滑。实时暂停时，`FileInputTransition` 在文件进入效果链之前处理衔接，插件有机会继续生成尾音。在线录制与离线写入有各自的长度规则。

</details>

<details>
<summary><strong>异步加载插件与硬件往返测量</strong></summary>

#### 3.3　Bypass、Power 和异步实例的寿命

| 动作 | 插件实例 | 对时间轴的影响 |
|---|---|---|
| Bypass | 继续运行，输出逐步切到对齐的干声 | 保留原延迟 |
| Bypass All | `forcedBypass` 叠加在各槽自己的旁通选择上 | 解除后各槽仍保留之前的选择 |
| Power Off | 保存状态、撤下监听器、移出实例并释放 | 暂停播放，重新计算启用插槽的总延迟 |
| Power On | 异步新建，恢复状态并重新 `prepare` | 重建延迟关系，再准备播放 |

异步加载有个容易遗漏的场景。用户打开插槽，加载尚未完成时又将它关闭。实例创建成功了，但这个成功结果已经过期。`setEnabledAsync` 在开始时记录插槽 ID 和请求代数，在回调中重新查找插槽。列表行号可能改变，原先的裸指针也可能失效。

```cpp
// Engine::setEnabledAsync · 在图锁内重新确认目标，锁外通知 UI
if (lifetime.expired()) return;
auto result = [&]() -> juce::Result {
    const juce::ScopedLock guard(impl->lock);
    auto* slot = findById(id);
    if (isBusy() || !slot || slot->powerGeneration != generation)
        return juce::Result::fail("Stale power-on request");
    if (!instance || !configureStereoInsert(*instance))
        return juce::Result::fail("Cannot prepare stereo insert");
    restorePluginState(*instance, slot->parkedState);
    attachAndPrepare(*slot, std::move(instance));
    ++impl->scanRevision;
    return juce::Result::ok();
}();
completion(result);
```

关闭已有实例时，宿主要求先关闭编辑器。将实例移出图后，再在图锁外执行暂停处理、解除 playhead、释放资源和销毁。这样可以缩短锁内停留时间，也把插件自己的清理代码和仍在使用的图分开。

#### 3.4　硬件插入怎样测量往返延迟

硬件槽把一对通道发给外部设备，再从另一对输入读回处理结果。发送、返回和干湿比例分别平滑。M/S 模式以 `(L+R)/√2` 和 `(L−R)/√2` 发送，用同一正交变换恢复左右声道。接下来要解决的是接口缓存、驱动与外部处理器叠加的延迟。

`Engine::pingHardwareIO` 在回调中发出探测信号并记录返回。录制结束后，工作线程做归一化互相关。先对参考信号去均值，再用两个前缀和数组取得任意候选窗口的和与平方和。每换一个延迟，只需重新计算点积，窗口能量可以常数时间取得。

```cpp
// PingAnalysis.h · n 为探测信号长度
for (int lag = minLag; lag <= maxLag; ++lag) {
    const double sum = sums[lag+n] - sums[lag];
    const double energy = squares[lag+n] - squares[lag] - sum*sum/n;
    if (energy < 1e-14) continue;
    double dot = 0;
    vDSP_dotprD(ref, 1, capture+lag, 1, &dot, n);
    const double r = dot / std::sqrt(refEnergy * energy);
    if (std::abs(r) > std::abs(best.r)) best = {lag, r};
}
```

取相关系数的绝对值可以识别反相返回。相关幅度至少 0.5，峰值至少 0.0001 且低于 0.999，才接受候选。左右延迟差若超过 32 帧与约 1 ms 两者中的较大值，则拒绝更新。通过后取较长一侧。实际补偿以显式测量值为先，否则使用驱动延迟，再加用户偏移并限制到非负。

</details>

<details>
<summary><strong>扫描结果失效与在线、离线导出</strong></summary>

#### 3.5　一次全曲扫描需要两种版本号

扫描期间，用户可能在插件原生窗口里改了阈值。此时有两个独立风险：扫描完成后恢复旧快照会覆盖刚才的操作，展示旧的响度读数又会误导下一次调节。`pluginEdits` 保护单个插件的设置，`scanRevision` 判断整条链的读数是否仍然有效。

```cpp
// Engine::scanMaster · 进入扫描时保存
result.graphRevision = masterScanRevision();
for (auto& s : slots)
    if (s->plugin) saveState(*s, s->pluginEdits.load());

// Restore 析构时 · 成功、取消、提早返回都经过这里
for (auto& saved : savedStates)
    if (saved.slot->pluginEdits.load() == saved.editCount)
        restoreSnapshot(saved);
prepareAndPrime(savedPosition, savedPlaying);

// MainComponent · 完成后再决定是否展示
if (pendingScanRevision == engine.masterScanRevision())
    displayReading(pendingScan);
```

插件通知也有噪声。JUCE 参数分类高 16 位为 2 的只读仪表更新不会让整首扫描失效。切换程序、改变延迟、修改可写参数等操作会更新版本。宿主主动恢复时用作用域标志避免把自己的动作再记成一次编辑。

计量本身也需要时间上下文。`MeterState` 用四级二倍过采样估计 True Peak，以 100 ms 为步长积累 K 加权能量。积分响度先排除低于 −70 LUFS 的窗，再用保留窗口平均能量的 0.1 倍计算相对门限。先在线性域平均再换算成 LUFS，避免对分贝数直接做算术平均。实时计量由 `LiveMeterWorker` 分担。

#### 3.6　把第一个有效样本放到 WAV 的第 0 帧

回到本章的 1,664 帧延迟。在 1,024 帧的离线循环里，第一块完全落在预热区。第二块前 640 帧仍是预热，只有余下 384 帧可以写入。源文件读完后还要继续喂零，让最后的有效样本走完插件链。

```cpp
// Engine::exportMaster · raw 跟踪送入量，written 跟踪交付量
int64_t raw = 0, written = 0;
while (written < frames && !cancel.load()) {
    const int n = int(std::min<int64_t>(1024, frames + delay - raw));
    if (n <= 0) break;
    fill(n);
    process(n);
    if (latencyMismatch) return failLatencyChange();
    const auto skip = std::max<int64_t>(0, delay-raw);
    const auto count = std::min(std::max<int64_t>(0, n-skip), frames-written);
    if (count > 0) {
        check(writer.append(L+skip, R+skip, int(count)));
        written += count;
    }
    raw += n;
}
```

**可运行 · Python 3**　把时间轴写成半开区间，单独验证“写出的帧数等于要求的帧数”。这里用 2,500 帧的小文件，最后一次调用也只有一小段。

```python
def written_spans(length, delay, block):
    end = length + delay
    for pos in range(0, end, block):
        yield max(0, min(pos + block, end) - max(pos, delay))

assert list(written_spans(2500, 1664, 1024)) == [0, 384, 1024, 1024, 68]
for latency in (0, 1, 127, 128, 129, 1664):
    for size in (1, 127, 128, 1024):
        assert sum(written_spans(2500, latency, size)) == 2500
```

在线导出由硬件时钟驱动，启用外部硬件时必须走这条路径。设备率必须与源率一致。回调只把已扣除延迟的有效区间放进 FIFO，写线程每次最多取 4,096 帧。环形缓冲回绕时，读写两端都可能得到两个连续区间。写文件线程来不及取走数据会导致溢出，连续五秒无进展也会中止。

```cpp
// 回调发布完整区间。空间不足时中止，避免静默丢帧。
fifo.prepareToWrite(count, a, na, b, nb);
if (na + nb < count) {
    recordOverrun = true;
    recording = false;
    recordFinished = true;
    return;
}
for (int ch = 0; ch < 2; ++ch) {
    fifoData.copyFrom(ch, a, block, ch, begin, na);
    if (nb) fifoData.copyFrom(ch, b, block, ch, begin + na, nb);
}
fifo.finishedWrite(count);
```

两种方式最后都进入 `PcmWriter`。它调用第一章的量化器，将 16 或 24 bit PCM 按左右交错、小端顺序写入临时 WAV，结束时回填长度。取消、插件延迟突变、在线设备变化和量化过载都会阻止替换目标。延迟补偿会补足移位的样本，混响尾音则由另一个 `tailSeconds` 参数决定。当前主界面提交的导出请求把它设为 0。

**定位回归**　用 `master_latency_edges_v002.cpp` 检查延迟与块长的边界，用 `master_precision_dec05.cpp` 追踪精度转换，用 `master_scan_revision.cpp` 检查原生插件通知。三个问题分别发生在帧位置、数据表示与结果有效期，单看导出是否生成文件无法区分。

</details>

[下一章 · 04 应用外壳与桌面交互](#shell)

<a id="shell"></a>

## 04　应用外壳与桌面交互

### 听歌时打开设置，为什么音乐还能继续？

这里的应用外壳包括主窗口、页面、按钮、插件窗口和快捷键。它还负责把操作交给正确的音频模块。比如你在纯播放页听到 1 分 12 秒，想打开设置看看耳机接在哪台设备上。只是查看设备名称，没必要把正在播放的曲目停下来。

如果程序规定“哪个页面在前台，哪个页面就控制音频设备”，点开设置时，纯播放程序就得把设备交出去。为避免这种中断，主窗口分别记录**屏幕上显示哪一页**和**谁在给设备送音乐**。这两件事可以独立改变。

| 操作 | 屏幕显示 | 谁在使用设备 |
|---|---|---|
| 播放歌曲 | 纯播放 | 独立播放程序持续送出音乐 |
| 打开设置 | 设置 | 仍由原播放程序使用，可以查看设备，暂时不能改动播放格式 |
| 返回纯播放 | 纯播放 | 沿用同一个播放程序，从当前进度继续 |
| 暂停后切换到母带 | 母带 | 播放程序释放设备，母带引擎随后重新打开它 |

以下代码处理表格中的第二步。`tab` 是当前页，`which` 是想去的页面。项目用 3 表示纯播放，用 2 表示设置。`pureHeldOnSettings` 记录打开设置后是否仍由纯播放使用设备。

```cpp
// MainComponent::showTab
if (tab == 3 && which == 2) {
    if (purePlayer.isPlaying()) {
        pureHeldOnSettings = true; // 保留播放进程和当前曲目
        tab = 2;                   // 只切换可见页面
        startTimerHz(60);          // 刷新界面，音频仍由设备按自己的时钟取走
    } else {
        leavePurePaused(2);        // 已暂停，记住位置并开始交还设备
    }
}
```

最后一步需要等设备真正释放。程序会记住曲目和暂停位置，等独立播放程序退出，再通过设备的唯一标识符（UID）找回原来的设备。即使两台设备显示相同的名字，也能按标识符区分。交接期间再点击其他页面，不会重复启动第二次交接。

**怎样检查？** 在 1 分 12 秒时打开设置，停留约 5 秒再返回。音乐应该连续播放，进度应在 1 分 17 秒附近。接着暂停并切换到母带页，检查恢复的设备是否正确、是否只打开了一次。

<details>
<summary><strong>流程图 · 窗口布局、输入焦点与快捷键</strong></summary>

```mermaid
flowchart TD
    A["Application"] --> W["MainWindow"]
    W --> M["MainComponent"]
    M --> E["Engine · Mastering"]
    M --> R["Render worker · Upsampling"]
    M --> P["PurePlayerPanel"]
    P --> C["PurePlayerClient"]
    C -->|JSON| H["JhPurePlayer"]
    M --> S["Settings · device profiles"]
    M --> V["PluginWindow"]
    V --> N["MacEditorHost.mm · AppKit"]
```

#### 4.1　窗口、控件和页面各自持有什么

`Application` 持有 `std::unique_ptr<MainWindow>`。主窗口通过 `setContentOwned` 接管 `MainComponent`，后者长期持有工作区的控件、音频引擎、纯播放面板和任务状态。多数页面切换通过可见性和布局完成，已经打开的文件与插件不必随页面重新构造。

```cpp
// Main.cpp · 四个按钮汇入同一入口
masterTab.onClick   = [this] { showTab(0); };
upTab.onClick       = [this] { showTab(1); };
settingsTab.onClick = [this] { showTab(2); };
pureTab.onClick     = [this] { showTab(3); };

// 切换获准后，根据当前页面更新控件组。
for (auto* c : masterOnly)   c->setVisible(tab == 0);
for (auto* c : upOnly)       c->setVisible(tab == 1);
for (auto* c : settingsOnly) c->setVisible(tab == 2);
purePlayer.setVisible(tab == 3);
updateEnabled();
resized();
repaint();
```

`paint` 绘制背景和分区，`resized` 为子控件分配矩形，`updateEnabled` 单独决定当前能操作什么。这样，显示设备的名称、允许用户打开设置页、允许用户改采样率可以是三个不同的决定。

#### 4.2　英文标签变长后，下面的仪表往哪里移

`Language.h` 在调用点保留简体中文和英文，繁体中文由项目内的字词转换逻辑生成。问题出在布局上。母带页设备栏有四个开关，英文说明可能多占一行。固定高度会挤到下方仪表，任由右栏变宽又可能遮住左侧按钮。

```cpp
// MainComponent::masterColumnWidth + resized
const int ceiling = std::max(324, std::min(getWidth()/2, getWidth()-680));
const int width = std::clamp(widestToggle + 34, 324, ceiling);
const int span = std::max(80, std::max(140, width-38) - toggleTextLeft(24) - 2);
int togglesHeight = 0;
for (auto* t : deviceToggles) {
    const auto text = t->getButtonText();
    const auto wrapped = wrapToggleLabel(text, 24, span);
    togglesHeight += toggleHeightForLabel(text, 24, span)
                   + (wrapped.lines.size() > 1 ? 4 : 8);
}
```

先给右栏设宽度上限，再按可用文本宽度计算每一行的实际高度，下面的内容跟着总高度移动。控件绘制与布局都依赖同一套标签测量函数。这样切换语言和拖动窗口边缘可以共用布局流程。

插件窗口还有反向的尺寸变化。第三方编辑器能主动改变大小。`PluginChrome` 接到 `childBoundsChanged` 时增加顶部控制栏高度，调整宿主容器。反过来，宿主给子控件设尺寸也会触发通知。局部作用域标志负责切断这个循环。

```cpp
void resized() override {
    const juce::ScopedValueSetter<bool> guard(inLayout, true);
    auto bounds = getLocalBounds();
    layoutToolbar(bounds.removeFromTop(headerHeight));
    body->setBounds(bounds);
}
void childBoundsChanged(juce::Component* child) override {
    if (child == body.get() && !inLayout)
        setSize(body->getWidth(), body->getHeight() + headerHeight);
}
```

#### 4.3　同一个空格键，三种播放动作

插件编辑器可以拥有独立的原生窗口，焦点未必落在 JUCE 主组件上。`MacEditorHost.mm` 用 Objective-C++ 连接 AppKit 的本地事件监视器，先排除带修饰键的事件，识别 `NSTextView`、`NSTextField` 和正在输入候选文字的响应者，再把事件交回 C++。这能让用户在插件中输入带空格的预设名，也能在调完旋钮后用空格重新播放。

```objective-c++
// MacEditorHost.mm · 仅呈现事件转发的末段
NSWindow* window = event.window ?: NSApp.keyWindow;
NSResponder* first = window.firstResponder;
if ([first isKindOfClass:[NSTextView class]] ||
    [first isKindOfClass:[NSTextField class]]) return event;
const bool press = event.type == NSEventTypeKeyDown && !event.isARepeat;
return dispatch((void*)window, press) ? nil : event;
```

```cpp
// Main.cpp · 回到 JUCE 后检查所属窗口与当前焦点
if (loadingTemplate || modalOpen() || tab == 2) return false;
if (!belongsToStudio(window) || editingTextIn(window)) return false;
if (press) handleTransportSpace();
return true;

void handleTransportSpace() {
    if (tab == 3) { purePlayer.toggle(); return; }
    if (tab == 1) { handleAuditionSpace(); return; }
    if (tab == 0 && playButton.isEnabled()) playButton.onClick();
}
```

`dispatch` 返回已处理时，AppKit 收到 `nil`，同一按键不会再触发一次默认操作。持续按住空格产生的重复事件也不会反复切换。`SpaceMonitor` 析构时移除监视器。另一条鼠标路径按窗口顺序恢复已打开的编辑器层次，随后让选中的插件获得焦点。

拖入文件夹也由当前页面解释。纯播放页将路径交给 `PurePlaylist.h`。目录遍历跳过隐藏文件、不跟随符号链接，按路径自然排序并去重，每 32 首发送一批，最后一批附上无法读取的数量。`Track 2` 会排在 `Track 10` 前面。中途取消时，不再把尚未提交的批次追加到界面。

</details>

<details>
<summary><strong>切换页面、交还设备与后台任务</strong></summary>

#### 4.4　打开 Settings 时，设备仍归谁

假设纯播放正播到 1 分 12 秒。点 Settings，`tab` 变成 2，`pureHeldOnSettings` 仍然记录纯播放持有设备。这时主界面恢复计时器更新仪表，并锁住可能改变输出的设置。回到纯播放页可以继续使用原来的进程和游标。

| 当前状态和请求 | `showTab` 或 `timerCallback` 的动作 | 可以观察到什么 |
|---|---|---|
| 母带正在播放，切到升频 | `switchBlockReason` 返回原因 | 原播放继续，提示先暂停或停止 |
| 纯播放运行，进入设置 | 保留辅助进程并置位 `pureHeldOnSettings` | 曲目继续，音频设置只读 |
| 设置页中曲目停止 | 定时器检测到停止，进入 `leavePurePaused(2)` | 交还设备后可编辑设置 |
| 纯播放已暂停，切回母带 | 记录位置，异步关闭辅助进程，恢复主引擎 | 保留上次曲目与位置，重新协商母带监听时钟 |

```cpp
// MainComponent · 当前页和当前资源使用者可以不同
bool audioSettingsLocked() const {
    return routingBusy.load() || busy.load() || engine.isPlaying()
        || purePlayer.isPlaying() || pureHeldOnSettings;
}
```

进入纯播放时，主程序先保存输出选择和 UID，退出当前非混音流、释放主进程的 Hog 请求，再由 `Engine::parkForPurePlayback` 保存设备配置，移除回调、关闭设备、等待计量线程空闲。此时第二章的辅助进程才有机会获得同一设备的所有权。

```cpp
// leavePurePaused · 返回主引擎的顺序
rememberPurePosition();
routingBusy = true;
const auto safe = juce::Component::SafePointer<MainComponent>(this);
purePlayer.deactivateAsync([safe] {
    if (!safe) return;  // 用户可能已经关闭主窗口
    auto r = safe->engine.restoreAfterPurePlayback(safe->pureBufferChoice());
    safe->refreshDeviceCapabilities();
    safe->applyOwnership(true);
    safe->routingBusy = false;
    if (r.wasOk()) safe->negotiateVisibleMonitor();
    else safe->showRestoreError(r);
    safe->updateEnabled();
});
```

这里还有一个容易重现的边界情况。用户从设置页切回升频，辅助进程仍在退出时又点了一次母带。`showTab` 在 `routingBusy` 为真时直接返回，因此只有第一次请求能启动交接。`timerCallback` 也在这个阶段跳过设备刷新。

交接顺序中有一个细节。返回升频页之前，要先结束设备交接状态，再调用 `ensureUpsamplingMonitorRate`。否则它会发现 `routingBusy` 仍为真，拒绝本次交接所必需的时钟请求。`SafePointer` 只处理对象是否还存在，设备是否就绪仍由 `restoreAfterPurePlayback` 的返回值说明。

**可运行 · C++17**　把界面控件拿掉，保留 `audioSettingsLocked` 的五个输入。下面四个断言覆盖播放、留在设置页、交接进行中、恢复空闲四种状态。它们只验证界面判断，设备实际释放时间要从 Core Audio 和进程事件观察。

```cpp
struct Activity {
    bool routing, job, mastering, pure, heldOnSettings;
    constexpr bool locked() const {
        return routing || job || mastering || pure || heldOnSettings;
    }
};
int main() {
    static_assert( Activity{false, false, false, true,  false}.locked());
    static_assert( Activity{false, false, false, false, true }.locked());
    static_assert( Activity{true,  false, false, false, false}.locked());
    static_assert(!Activity{false, false, false, false, false}.locked());
}
```

#### 4.5　从点击导出到显示“完成”

`startRender` 在消息线程读取当前选项。升频路径按值捕获源文件、目标、选项和文件标识。母带路径组装 `MasterExportOptions`。工作线程运行期间，界面可以继续绘制。交互层只读取进度、状态文本和完成标志。

```cpp
// Main.cpp · 工作线程完成时发布结果
void finishJob(bool ok, const juce::String& message) {
    success = ok;
    {
        std::lock_guard<std::mutex> lock(messageMutex);
        jobMessage = message;
    }
    jobDone = true;
}

// timerCallback · 消息线程先回收线程，再读取完整结果
if (jobDone) {
    if (worker.joinable()) worker.join();
    busy = false;
    jobDone = false;
    if (pendingClearTab >= 0)
        clearModule(std::exchange(pendingClearTab, -1));
    else
        presentCompletedJob();
}
```

取消操作只提出请求。工作线程在读文件、建表、处理块或等待设备时检查 `cancel`，离开相应作用域后释放临时资源。如果用户一边取消一边清空模块，`pendingClearTab` 把清空动作推迟到线程已经退出。这样，上一任务不会在下一首曲目开始时又把旧结果填回界面。

同一个完成标志也解释了为什么“进度 100%”和“文件可用”之间可能有时间差。第一章的在线转换还要等设备、计量和最终写入。第三章的导出还要回填 WAV 长度并完成目标替换。`sendToPlayer` 检查当前是否空闲与文件是否存在，只有 `showTab(3)` 确实切换成功，才把结果交给纯播放面板。

</details>

<details>
<summary><strong>设备偏好、模板恢复与性能分析</strong></summary>

#### 4.6　哪些设置跟着设备，哪些跟着工程

| 持久化对象 | 关键字段 | 重新打开时的行为 |
|---|---|---|
| `AtelierPreferences` | 语言、输出 UID、页面选择项、算法 ID、设备策略 | 恢复界面偏好，再查询当前硬件能力 |
| `AtelierSession` | 源路径、插件描述、状态、顺序和旁通 | 在原素材上重建处理链 |
| `AtelierMasterTemplate` | 链路和导出选项，不绑定原文件 | 将同一套处理配置应用到另一份素材 |

菜单里的序号不是持久化键。`SelectionCatalog.h` 保存引擎 ID，JUCE 的 ComboBox 保留 0 表示未选择，因此界面条目用 `id + 1`。以 NS16 为例，它的 DSP ID 是 10，界面 ID 是 11，即使现在排在第三项也一样。历史配置若指向暂时未列出的旧算法，`AlgorithmMenu.h` 只为当前恢复项追加一个旧版条目。

```cpp
for (const int id : active)
    box.addItem(names.at(id), id+1);
if (valid(saved) && !contains(active, saved))
    box.addItem(names.at(saved)+legacySuffix, saved+1);
box.setSelectedId(saved+1, juce::dontSendNotification);
const int engineId = box.getSelectedId()-1;
```

还原模板的难点在插件实例。XML 中的描述和 Base64 状态块只能说明需要创建什么。有些 AU 实例必须异步创建。如果加载第六只插件失败，用户仍需要正在工作的旧链。`PendingRack` 先独立持有候选插槽，每完成一只才继续下一只。

```cpp
// Engine::Impl::restoreNext · 缩写异步递进过程
if (busy || next->request != templateRequest) return cancelRestore();
index = nextEnabledNativeSlot(*next, index);
if (index == next->slots.size()) {
    if (!validateRoutesAndDisjointChannels(*next)) return rejectRack();
    closeOldEditors();
    installRack(*next, positionSeconds.load());
    return;
}
createAsync(next->slots[index]->description,
    [this, weak, next, index](auto instance, auto error) {
        if (weak.expired()) return;
        auto r = attachRestoredInstance(*next->slots[index], std::move(instance), error);
        if (r.failed()) return report(r);
        restoreNext(next, index+1);
    });
```

请求号挡住后到的旧模板，弱引用防止宿主销毁后继续安装。最后检查硬件槽之间有没有重叠的发送或返回通道，再关闭旧编辑器并替换处理链。和第三章的单槽异步加载相比，这里的提交单位已经扩大为整套插件配置。

#### 4.7　CPU 面板如何解释一次播放中断

三个工作区有不同的时间约束。`ThreadScheduling.h` 只为程序自行创建的辅助线程请求服务等级。升频在线生产者和母带在线写入线程请求 `USER_INTERACTIVE`，计量线程请求 `USER_INITIATED` 并设置相对优先级 −4。Core Audio 自主管理设备回调。离线插值和系数计算用 GCD 的 `dispatch_apply_f` 在用户发起的队列上分块。

```cpp
// DSP.cpp · benchmarkAudio · 把音频时长除以计算耗时
const double average = testedSeconds / std::max(1e-9, processingSeconds);
const double worst = worstBlockAudioSeconds / std::max(1e-9, worstBlockSeconds);
const bool realtimeCapable = average >= 1.30 && worst >= 1.15;
```

假设 10 秒音频花 6 秒生成，平均速度是 1.67×。其中一块含 20 ms 音频却花 19 ms 才算完，最慢块速度只有 1.05×。它能在平均意义上追上播放，却没有通过这里的余量判断。`StreamMonitor.h` 的 PCM 输出在正常启动时先预缓冲，阈值取队列一半容量和约四分之一秒中的较小值。真正播放中发生非预期欠载则报告失败。

`CoreWorkTimer` 使用线程 CPU 时间，进入与退出时读取核心编号。线程中途迁移且首尾编号不同时，耗时按两端平分。线程局部标志避免嵌套计时重复累计。面板由此提供工作量估计，无法恢复采样间的每一次调度迁移。分析一次卡顿要把这些读数与最慢块耗时、FIFO 状态和设备时钟一起看。

基准记录也必须能追溯到具体的处理参数。`BenchmarkProfile::cellKey` 将源率和 Filter ID 作为共同前缀，PCM 分支追加目标采样率、位深、Dither，DSD 分支追加倍率及所用调制器。32 bit 浮点分支将 Dither 键归零，避免为不会执行的参数重复存储结果。`BenchmarkHistory::platform` 组合 CPU 型号和操作系统名，用来区分测量环境。

</details>

<details>
<summary><strong>跨模块排查一次完整导出与回放</strong></summary>

#### 4.8　把四章连起来的一次操作

拿同一份录音做一次完整检查。先在母带页插入已知延迟，导出与源文件等长的 WAV。将这份 WAV 转为 192 kHz 后送往纯播放，打开 Settings，再返回母带页。每一步都能指出上一步交付了什么，以及在哪里拒绝一个已经失效的结果。

| 检查点 | 预期证据 | 出错时先看哪里 |
|---|---|---|
| 母带写出 | 第一个有效样本位置正确，帧数与目标相等 | `raw`、`written`、`latencyMismatch` |
| 升频完成 | 文件标识仍匹配，最终量化成功，目标已提交 | `ProgramPendingOutput`、`RenderResult` |
| 纯播放启动 | 设备实际时钟、每帧字节数与映像一致 | `client`、`physical`、`converted`、`lockedBytes` |
| 打开设置 | 位置继续前进，设备选项锁定 | `pureHeldOnSettings`、`audioSettingsLocked` |
| 暂停并交还设备 | 辅助进程退出后恢复原 UID，核对缓冲与监听时钟 | `deactivateAsync`、`restoreAfterPurePlayback` |

这个顺序也适合排查故障。若导出的 WAV 起点正确，但纯播放位置不对，先检查设备帧率与游标换算。若只有从设置页返回才失败，沿着 `pureHeldOnSettings` 和 `routingBusy` 检查交接。这样可以先锁定问题发生在哪个模块，再决定是否需要进入逐样本计算。

</details>

[回到总览](#overview)
