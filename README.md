# CppMT4 SDK

> High-performance, modern **C++17** SDK for MetaTrader 4 algorithmic trading automation over gRPC.

[![Docs](https://img.shields.io/badge/docs-CppMT4-blue.svg)](https://metarpc.github.io/CppMT4/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

📄 **Full documentation**: [https://metarpc.github.io/CppMT4/](https://metarpc.github.io/CppMT4/)

CppMT4 connects to real MetaTrader 4 terminals through the MetaRPC gRPC gateway — read the account, stream live prices, and place/manage orders from C++.

**Connect to MT4.** [Find the C++ MT4 install command and docs](https://mrpc.pro/sdks/cpp?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=cppmt4_en&platform=mt4#mt4). [Preview the C++ REST request in LiveCodes](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22mt4--cpp%22) without a key. To check a [connected MT4 demo terminal](https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&utm_source=github&utm_medium=referral&utm_campaign=mt4_first_read&utm_content=cppmt4_en), run the copied example privately. Keep keys out of the browser editor. [Compare broker server latency](https://mrpc.pro/broker-ping?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=cppmt4_en) from Germany and Singapore.

[Check five sample quotes in C++](https://godbolt.org/clientstate/eyJzZXNzaW9ucyI6W3siaWQiOjEsImxhbmd1YWdlIjoiYysrIiwic291cmNlIjoiLy8gTWV0YVJQQyB8IFN5bnRoZXRpYyBxdW90ZXMgaW4gaW50ZWdlciBwb2ludHMsIHRpbWVzIGluIG1zLiBObyBhY2NvdW50IG5lZWRlZC5cbiNpbmNsdWRlIDxpb3N0cmVhbT5cbiNpbmNsdWRlIDxzdHJpbmc+XG5cbnN0ZDo6c3RyaW5nIGNoZWNrKGludCBiaWQsIGludCBhc2ssIGxvbmcgbG9uZyBhZ2VfbXMpIHtcbiAgICBpZiAoYWdlX21zIDwgMCkgcmV0dXJuIFwiZnV0dXJlXCI7XG4gICAgaWYgKGFnZV9tcyA+IDIwMDApIHJldHVybiBcInN0YWxlXCI7XG4gICAgaWYgKGFzayA8IGJpZCkgcmV0dXJuIFwiY3Jvc3NlZFwiO1xuICAgIHJldHVybiBcInNwcmVhZD1cIiArIHN0ZDo6dG9fc3RyaW5nKGFzayAtIGJpZCk7XG59XG5cbmludCBtYWluKCkge1xuICAgIGNvbnN0IGludCB0aWNrc1tdWzNdID0ge1xuICAgICAgICB7MTA4NDIwLDEwODQzMiw5ODAwfSwgezEwODQyMCwxMDg0MzIsNzk5OX0sXG4gICAgICAgIHsxMDg0MzIsMTA4NDIwLDk5MDB9LCB7MTA4NDIwLDEwODQzMiwxMDAwMX0sXG4gICAgICAgIHsxMDg0MjAsMTA4NDIwLDgwMDB9XG4gICAgfTtcbiAgICBmb3IgKGF1dG8gJnEgOiB0aWNrcylcbiAgICAgICAgc3RkOjpjb3V0IDw8IGNoZWNrKHFbMF0sIHFbMV0sIDEwMDAwTEwgLSBxWzJdKSA8PCAnXFxuJztcbn1cbiIsImV4ZWN1dG9ycyI6W3siY29tcGlsZXIiOnsiaWQiOiJnMTQyIiwibGlicyI6W10sIm9wdGlvbnMiOiIifSwic3RkaW4iOiIiLCJhcmd1bWVudHMiOiIifV19XX0=) in Compiler Explorer. Try changing the age of an MT4 quote. Use synthetic data only. [Local code and 16 language guides](https://github.com/MetaRPC/MetaRPC/tree/main/quote-check). [Check a live MT4 tick with OnSymbolTick](docs/MT4Account/5.%20Streaming_Methods/OnSymbolTick.md).

<details>
<summary>MT4 SDK setup and demo videos in 16 languages</summary>
<p>Choose your language to install the SDK. The video shows how to connect to MT4, read an account, open and close a trade, then disconnect. Follow along only on a demo account.</p>
<ul>
<li lang="en" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_en&amp;platform=mt4#mt4">English</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=en&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_en">Your first MT4 console workflow (4:51)</a></li>
<li lang="es" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_es&amp;platform=mt4#mt4">Español</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_es">Tu primer flujo de trabajo con MT4 (5:55)</a></li>
<li lang="pt" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_pt&amp;platform=mt4#mt4">Português</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_pt">Seu primeiro fluxo de trabalho no MT4 (5:41)</a></li>
<li lang="fr" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_fr&amp;platform=mt4#mt4">Français</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_fr">Votre premier parcours dans la console MT4 (5:50)</a></li>
<li lang="ru" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_ru&amp;platform=mt4#mt4">Русский</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_ru">Первый сценарий работы с MT4 (5:41)</a></li>
<li lang="zh" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_zh&amp;platform=mt4#mt4">中文</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_zh">首次使用 MT4 控制台 (5:45)</a></li>
<li lang="ja" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_ja&amp;platform=mt4#mt4">日本語</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_ja">MT4 コンソールを使ってみましょう (5:57)</a></li>
<li lang="ko" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_ko&amp;platform=mt4#mt4">한국어</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_ko">MT4 콘솔의 첫 번째 작업 흐름 (5:42)</a></li>
<li lang="vi" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_vi&amp;platform=mt4#mt4">Tiếng Việt</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_vi">Quy trình đầu tiên trên bảng điều khiển MT4 (4:51)</a></li>
<li lang="id" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_id&amp;platform=mt4#mt4">Bahasa Indonesia</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_id">Alur kerja pertama Anda di konsol MT4 (5:24)</a></li>
<li lang="th" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_th&amp;platform=mt4#mt4">ไทย</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_th">เริ่มใช้งานคอนโซล MT4 ครั้งแรก (5:03)</a></li>
<li lang="tr" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_tr&amp;platform=mt4#mt4">Türkçe</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_tr">MT4 konsolunda ilk iş akışınız (5:27)</a></li>
<li lang="ar" dir="rtl"><a href="https://mrpc.pro/sdks/cpp?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_ar&amp;platform=mt4#mt4">العربية</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_ar">خطواتك الأولى في وحدة تحكم MT4 (5:42)</a></li>
<li lang="hi" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_hi&amp;platform=mt4#mt4">हिन्दी</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_hi">MT4 कंसोल में आपका पहला वर्कफ़्लो। (5:32)</a></li>
<li lang="bn" dir="ltr"><a href="https://mrpc.pro/sdks/cpp?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_bn&amp;platform=mt4#mt4">বাংলা</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_bn">MT4 কনসোলে আপনার প্রথম কাজের ধাপ। (5:32)</a></li>
<li lang="ur" dir="rtl"><a href="https://mrpc.pro/sdks/cpp?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quickstarts&amp;utm_content=cppmt4_ur&amp;platform=mt4#mt4">اردو</a> · <a href="https://mrpc.pro/tutorials/console/mt4-workflow?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mt4_readme_walkthrough&amp;utm_content=cppmt4_ur">MT4 کنسول میں آپ کا پہلا ورک فلو۔ (5:19)</a></li>
</ul>
</details>

---

## 🧱 Three-layer architecture

| Layer | Type | What it gives you |
|-------|------|-------------------|
| Low | `MT4Account` | Raw gRPC: builds each proto `*Request`, attaches auth metadata, returns typed `*Data` payloads (or throws) |
| Mid | `MT4Service` | Friendly args and named C++ structs, times in UTC — a **protobuf-free** header |
| High | `MT4Sugar` | One-liners: balances, prices, order construction, pip-based SL/TP, risk sizing |

Each layer **owns** the one below (`sugar.service()`, `service.account()`); ready [Strategies](https://metarpc.github.io/CppMT4/Strategies/Strategies.Master.Overview/) build on top. Errors are exceptions (`ApiError` / `TransportError`); transient failures retry and a dropped terminal re-attaches automatically.

> **🆚 MT4, not MT5.** MT4 has **no "positions"** — market and pending orders share one list. There is **no DOM** and **no server-side pre-trade calculators**. A rejected trade carries **no retcode**: it throws `ApiError` with the **MQL4 error code** (e.g. `132` market closed, `130` invalid stops). Timeframes are in minutes (`Timeframe::H1 == 60`).

---

## 📦 Build

Requirements: a **C++17** compiler, **CMake ≥ 3.15** (Ninja recommended), and the **protobuf** + **grpc++** development packages (discovered via `pkg-config`).

```bash
# Debian / Ubuntu
sudo apt install build-essential cmake ninja-build pkg-config \
     libprotobuf-dev protobuf-compiler libgrpc++-dev protobuf-compiler-grpc

# MSYS2 (Windows, UCRT64)
pacman -S mingw-w64-ucrt-x86_64-{gcc,cmake,ninja,pkgconf,protobuf,grpc}

# macOS (Homebrew)
brew install cmake ninja pkg-config protobuf grpc
```

```bash
git clone https://github.com/MetaRPC/CppMT4.git
cd CppMT4
cmake -G Ninja -B build
cmake --build build
```

This produces the `metarpc_cppmt4` static library plus the **`demos`** launcher and the offline **`protobuf_inspector`** (both on by default). The gRPC contract ships as one version-independent file, [`proto/mt4_term_api.desc`](https://github.com/MetaRPC/CppMT4/blob/main/proto/mt4_term_api.desc); CMake runs **your** `protoc` on it at build time, so the generated stubs always match your installed protobuf — download that one file to build a client in any language.

To also build the minimal `quickstart` program, add `-DBUILD_EXAMPLES=ON`.

---

## 🚀 Minimal example

```cpp
#include <iostream>
#include <metarpc/mt4_sugar.hpp>
using namespace metarpc;

int main() {
    // host, port (API key read from MRPC_API_KEY, or pass it to the constructor; empty → TRIAL)
    MT4Sugar sugar("mt4.mrpc.pro", 443);

    sugar.connect(1235959737, "password", "EGlobal-Demo");   // login, password, broker server name
    std::cout << "balance " << sugar.getBalance()
              << "  bid " << sugar.getBid("EURUSD") << "\n";

    int ticket = sugar.buyMarket("EURUSD", 0.01);            // returns 0 if the broker rejects it
    if (ticket) sugar.closeOrder(ticket);

    sugar.disconnect();
}
```

Link it:

```cmake
add_subdirectory(CppMT4)
target_link_libraries(my_app PRIVATE metarpc_cppmt4)
```

---

## 🏃 Running the examples

Settings come from `examples/demos/config/config.json` **and/or** environment variables — **env vars override the file**:

```json
{ "user": 1235959737, "password": "YourPassword", "grpc_server": "mt4.mrpc.pro:443",
  "mt_cluster": "EGlobal-Demo", "api_key": "", "test_symbol": "EURUSD", "test_volume": 0.01 }
```

```bash
export MT4_LOGIN=1235959737        # Windows PowerShell: $env:MT4_LOGIN="1235959737"
export MT4_PASSWORD="YourPassword"
export MT4_SERVER="EGlobal-Demo"
export MRPC_API_KEY="your_api_key"  # defaults to TRIAL if unset
```

Then launch the **interactive menu** and pick a demo by number, or run one directly:

```bash
./build/demos                # interactive menu (lowlevel / service / sugar / orchestrators / preset)
./build/demos 6              # run demo [6] (Sugar basics) directly
./build/protobuf_inspector   # offline: explore the gRPC messages, fields & enums
```

On Windows you can also use the helper script: `.\run.bat` (optionally `.\run.bat <YOUR_API_KEY>`).

---

## 🔑 API key & authentication

Connecting to MetaRPC production (`mt4.mrpc.pro:443`) uses one of:

1. **Your API key** — sign up free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=cppmt4_en) and generate a key in the portal at [https://mrpc.pro/my](https://mrpc.pro/my) under **API Keys**.
2. **TRIAL access** — leave the key empty to use the shared trial gateway (fine for demo accounts and evaluation).

The SDK reads the `MRPC_API_KEY` environment variable (falling back to `TRIAL`) and sends it as the `apikey` metadata header on every call. You can also pass the key to the layer constructor or set `api_key` in `config.json`.

### Automatic session id

Two things authenticate each request: your **`apikey`** and a terminal **session id**. You don't fetch the id — `connect()` obtains it from the gateway (`ConnectEx` → `terminalInstanceGuid`), and the SDK attaches it to every later call and stream automatically (read it via `terminalGuid()`).

---

## 🌐 Production endpoints

| Environment | Host | Port | Protocol |
| :--- | :--- | :--- | :--- |
| **Production** | `mt4.mrpc.pro` | `443` | TLS / gRPC |
| **Direct API UI (Swagger)** | `https://mt4.mrpc.pro/apiui` | `443` | HTTPS |
| **Portal Dashboard** | `https://mrpc.pro/my` | `443` | HTTPS |
| **Registration / API Key** | `https://mrpc.pro/signup` | `443` | HTTPS |

---

## 📄 Documentation & guides

Full docs at [https://metarpc.github.io/CppMT4/](https://metarpc.github.io/CppMT4/):

- 🚀 **[Getting Started](https://metarpc.github.io/CppMT4/All_Guides/GETTING_STARTED/)** & **[Your First Project](https://metarpc.github.io/CppMT4/All_Guides/Your_First_Project/)**
- 🧱 **[Project Map](https://metarpc.github.io/CppMT4/All_Guides/PROJECT_MAP/)** — the three layers and source layout
- 📡 **[gRPC Streaming](https://metarpc.github.io/CppMT4/All_Guides/GRPC_STREAM_MANAGEMENT/)** — live ticks, trade events, order-profit snapshots
- 📊 **[Return Codes](https://metarpc.github.io/CppMT4/All_Guides/RETURN_CODES_REFERENCE/)** & **[ENUMs](https://metarpc.github.io/CppMT4/All_Guides/ENUMS_USAGE_REFERENCE/)** & **[Protobuf Inspector](https://metarpc.github.io/CppMT4/All_Guides/PROTOBUF_INSPECTOR_GUIDE/)**
- 💼 **API reference** — [MT4Account](https://metarpc.github.io/CppMT4/MT4Account/MT4Account.Master.Overview/) · [MT4Service](https://metarpc.github.io/CppMT4/MT4Service/MT4Service.Overview/) · [MT4Sugar](https://metarpc.github.io/CppMT4/MT4Sugar/MT4Sugar.API_Overview/)

---

## 📜 License

MIT
