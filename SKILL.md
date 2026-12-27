# Android 广告 SDK 初始化定位（去广告逆向）

## 概述

在 Android APK 去广告逆向中，大多数软件将各厂商广告聚合到第三方聚合 SDK，存在一个总开关初始化入口。只需定位并修改总初始化一处，即可去除广告。本 skill 提供各广告厂商 SDK 的初始化类名与方法签名（smali 签名），用于快速定位总开关。

适用场景：APK 去广告、smali 修改、广告 SDK 初始化入口定位。当用户要求去除某 APK 中的广告、定位广告初始化调用时使用。

## 核心方法论

1. **定位聚合总开关**：多数软件把所有广告聚合成第三方广告，有一个总开关初始化。随便找其中一个广告厂商 SDK 的调用点（本文档中的签名），向上追踪调用者，很快能定位到总开关初始化方法。
2. **包名推路径**：看入口启动类和包名，通常聚合 SDK 位于包名路径下。例如包名 `com.mfcloudcalculate.networkdisk`，启动类路径一般是 `com.mfcloudcalculate`，聚合 SDK 大概率在该路径内。部分软件包名与入口不同，但原理一致。
3. **签名仅作定位参考**：以下搜索特征不一定全部准确，仅用于定位；去广告仍需自行分析。更准确签名可查各厂商广告开发手册。
4. **配合 AI 使用**：将这些签名作为提示词交给 AI，AI 可在几分钟内完成一个软件的去广告分析。
5. **接力更新**：遇到新厂商广告 SDK，按同样格式补充到本清单。

## 通用修改策略

- 找到总初始化方法后，一般只需修改一处（如让 init 返回 false/0，或移除调用），而不是逐个禁用每家广告。
- 带返回值的 init（`->init(...)Z`）可让方法直接 `return 0` / `const/4 v0, 0x0` + `return v0`。
- void 型 init 可将调用指令（invoke-*)整行删除或 nop。
- `isInitialized()`/`isInit()` 返回 Z 的，可让其恒返回 0，跳过后续广告逻辑。

## 各厂商 SDK 初始化签名清单

### 优量汇广点通（腾讯）
- 类：`Lcom/qq/e/comm/managers/GDTAdSdk;`、`Lcom/qq/e/comm/managers/GDTADManager;`
- `Lcom/qq/e/comm/managers/GDTAdSdk;->init(Landroid/content/Context;Ljava/lang/String;)V`
- `Lcom/qq/e/comm/managers/GDTADManager;->initWith(Landroid/content/Context;Ljava/lang/String;)Z`
- `Lcom/qq/e/comm/managers/GDTADManager;->isInitialized()Z`
- `Lcom/qq/e/comm/managers/GDTAdSdk;->initWithoutStart(Landroid/content/Context;Ljava/lang/String;)V`（上面 3 个可能已废弃）

### 腾讯音乐广告（TME）
- 类：`Lcom/tencentmusic/ad/TMEAds;`
- `Lcom/tencentmusic/ad/TMEAds;->isInitialized()Z`
- `Lcom/tencentmusic/ad/TMEAds;->init(Landroid/content/Context;Ljava/lang/String;Lcom/tencentmusic/ad/core/InitParams;)V`

### 百度
- 类：`Lcom/baidu/mobads/sdk/api/BDAdConfig;`
- `Lcom/baidu/mobads/sdk/api/BDAdConfig;->init()V`

### 华为
- 类：`Lcom/huawei/openalliance/ad/inter/IHiAd;`
- `Lcom/huawei/openalliance/ad/inter/IHiAd;->isEnableUserInfo()Z`
- `Lcom/huawei/openalliance/ad/inter/IHiAd;->enableUserInfo(Z)V`

### 荣耀
- 类：`Lcom/hihonor/adsdk/base/HnAds;`
- `Lcom/hihonor/adsdk/base/HnAds;->init(Landroid/content/Context;Lcom/hihonor/adsdk/base/init/HnAdConfig;)V`

### 京东云
- 类：`Lcom/jd/ad/sdk/JadYunSdk;`
- `Lcom/jd/ad/sdk/JadYunSdk;->init(Landroid/app/Application;Lcom/jd/ad/sdk/JadYunSdkConfig;)V`

### 快手
- 类：`Lcom/kwad/sdk/api/KsAdSDK;`
- `Lcom/kwad/sdk/api/KsAdSDK;->init(Landroid/content/Context;Lcom/kwad/sdk/api/SdkConfig;)Z`

### 小米
- 类：`Lcom/miui/zeus/mimo/sdk/MimoSdk;`
- `Lcom/miui/zeus/mimo/sdk/MimoSdk;->init(Landroid/content/Context;Lcom/miui/zeus/mimo/sdk/MimoSdk$InitCallback;)V`

### 汇量科技（Mintegral）
- 类：`Lcom/mbridge/msdk/MBridgeSDK;`、`Lcom/mbridge/msdk/system/a;`
- `Lcom/mbridge/msdk/MBridgeSDK;->init(Ljava/util/Map;Landroid/app/Application;)V`
- `Lcom/mbridge/msdk/MBridgeSDK;->init(Ljava/util/Map;Landroid/content/Context;Lcom/mbridge/msdk/out/SDKInitStatusListener;)V`
- `Lcom/mbridge/msdk/MBridgeSDK;->init(Ljava/util/Map;Landroid/content/Context;)V`
- `Lcom/mbridge/msdk/MBridgeSDK;->init(Ljava/util/Map;Landroid/app/Application;Lcom/mbridge/msdk/out/SDKInitStatusListener;)V`
- `Lcom/mbridge/msdk/MBridgeSDK;->init(Ljava/util/Map;Landroid/app/Application;)V`
- `Lcom/mbridge/msdk/system/a;->a()V`

### Convergemob（NagaSdk，不知名）
- 类：`Lcom/convergemob/naga/NagaSdk;`
- `Lcom/convergemob/naga/NagaSdk;->init(Landroid/content/Context;Lcom/convergemob/naga/NagaSdkConfig;)V`

### OPPO
- 类：`Lcom/heytap/msp/mobad/api/MobAdManager;`
- `Lcom/heytap/msp/mobad/api/MobAdManager;->init(Landroid/content/Context;Ljava/lang/String;Lcom/heytap/msp/mobad/api/InitParams;)V`
- `Lcom/heytap/msp/mobad/api/MobAdManager;->init(Landroid/content/Context;Ljava/lang/String;Lcom/heytap/msp/mobad/api/InitParams;Lcom/heytap/msp/mobad/api/listener/IInitListener;)V`

### Sigmob
- 类：`Lcom/sigmob/windad/WindAds;`、`Lcom/sigmob/windad/WindAdOptions;`
- `Lcom/sigmob/windad/WindAds;->sharedAds()Lcom/sigmob/windad/WindAds;`
- `Lcom/sigmob/windad/WindAdOptions;-><init>(Ljava/lang/String;Ljava/lang/String;)V`
- `Lcom/sigmob/windad/WindAds;->isInit()Z`
- `Lcom/sigmob/windad/WindAds;->init(Landroid/content/Context;Lcom/sigmob/windad/WindAdOptions;Lcom/sigmob/windad/OnInitializationListener;)Z`

### 穿山甲（字节跳动，最常见）
- 类：`Lcom/bytedance/sdk/openadsdk/TTAdSdk;`、`Lcom/bytedance/sdk/openadsdk/TTAdManager;`、`Lcom/bytedance/sdk/open/douyin/a;`、`Lcom/bytedance/sdk/openadsdk/TTAdNative;`
- `Lcom/bytedance/sdk/openadsdk/TTAdSdk;->init(Landroid/content/Context;Lcom/bytedance/sdk/openadsdk/TTAdConfig;)Z`（大多数情况用这个）
- `Lcom/bytedance/sdk/openadsdk/TTAdSdk;->init(Landroid/content/Context;Lcom/bytedance/sdk/openadsdk/TTAdConfig;Lcom/bytedance/sdk/openadsdk/TTAdSdk$InitCallback;)V`
- `Lcom/bytedance/sdk/openadsdk/TTAdSdk;->getAdManager()Lcom/bytedance/sdk/openadsdk/TTAdManager;`
- `Lcom/bytedance/sdk/open/douyin/a;->init(Lcom/bytedance/sdk/open/douyin/DouYinOpenConfig;)Z`
- `Lcom/bytedance/sdk/openadsdk/TTAdManager;->createAdNative(Landroid/content/Context;)Lcom/bytedance/sdk/openadsdk/TTAdNative;`

### 友盟（Umeng）
- 类：`Lcom/umeng/union/UMUnionSdk;`、`Lcom/umeng/commonsdk/UMConfigure;`
- `Lcom/umeng/union/UMUnionSdk;->init(Landroid/content/Context;)V`
- `Lcom/umeng/commonsdk/UMConfigure;->init(Landroid/content/Context;Ljava/lang/String;Ljava/lang/String;ILjava/lang/String;)V`

### vivo
- 类：`Lcom/vivo/mobilead/manager/VivoAdManager;`
- `Lcom/vivo/mobilead/manager/VivoAdManager;->init(Landroid/app/Application;Lcom/vivo/mobilead/model/VAdConfig;Lcom/vivo/mobilead/manager/VInitCallback;)V`

### 枫岚互联（Maplehaze / MHAdSDK，北京格瑞创新科技）
- 类：`Lcom/maplehaze/adsdk/MaplehazeSDK;`
- `Lcom/maplehaze/adsdk/MaplehazeSDK;->init(Landroid/content/Context;)V`

### 趣盟（Qumeng）
- 类：`Lcom/qumeng/advlib/api/AiClkAdManager;`
- `Lcom/qumeng/advlib/api/AiClkAdManager;->init(Landroid/content/Context;Ljava/lang/String;)V`

### AppicAd（APSDK，北京金域互动科技）
- 类：`Lcom/ap/android/trunk/sdk/core/APSDK;`
- `Lcom/ap/android/trunk/sdk/core/APSDK;->init(Landroid/content/Context;Ljava/lang/String;Lcom/ap/android/trunk/sdk/core/utils/b;)V`

### 倍孜广告（BeiZi / AdScope，上海倍孜网络技术）
- 类：`Lcom/beizi/fusion/BeiZis;`
- `Lcom/beizi/fusion/BeiZis;->init(Landroid/content/Context;Ljava/lang/String;Lcom/beizi/fusion/BeiZiCustomController;)V`

### WindMillAd 风车聚合
- 类：`Lcom/windmill/sdk/WindMillAd;`
- `Lcom/windmill/sdk/WindMillAd;->isInit()Z`
- `Lcom/windmill/sdk/WindMillAd;->initSDK(Landroid/content/Context;Ljava/lang/String;Lcom/windmill/sdk/WindMillAd$WindMillAdInitListener;)Z`

### AdMobile（ADSuyi）
- 类：`cn.admobiletop.adsuyi.ADSuyiSdk`
- 调用：`cn.admobiletop.adsuyi.ADSuyiSdk.init`

### Unity3d Ads
- 类：`Lcom/unity3d/ads/UnityAds;`
- `Lcom/unity3d/ads/UnityAds;->initialize(Landroid/content/Context;Ljava/lang/String;ZLcom/unity3d/ads/IUnityAdsInitializationListener;)V`
- `Lcom/unity3d/ads/UnityAds;->isInitialized()Z`（可跳转赋值 0）

### TapTap（多为游戏奖励，去广告意义不大）
- 类：`Lcom/tapsdk/tapad/TapAdManager;`、`Lcom/tapsdk/tapad/TapAdSdk;`
- `Lcom/tapsdk/tapad/TapAdManager;->init(Landroid/content/Context;Lcom/tapsdk/tapad/TapAdConfig;)V`
- `Lcom/tapsdk/tapad/TapAdSdk;->init(Landroid/content/Context;Lcom/tapsdk/tapad/TapAdConfig;)V`

### Yandex（俄罗斯最大广告平台）
- 类：`Lcom/yandex/mobile/ads/common/MobileAds;`
- `Lcom/yandex/mobile/ads/common/MobileAds;->initialize(Landroid/content/Context;Lcom/yandex/mobile/ads/common/InitializationListener;)V`

### 泛为 Fancy（PTG）
- 类：`Lcom/ptg/adsdk/lib/PtgAdSdk;`
- `Lcom/ptg/adsdk/lib/PtgAdSdk;->init(Landroid/content/Context;Lcom/ptg/adsdk/lib/PtgSDKConfig;)V`
- `Lcom/ptg/adsdk/lib/PtgAdSdk;->init(Landroid/content/Context;Lcom/ptg/adsdk/lib/PtgSDKConfig;Lcom/ptg/adsdk/lib/PtgAdSdk$Callback;)V`
- `Lcom/ptg/adsdk/lib/PtgAdSdk;->init(Landroid/content/Context;Lcom/ptg/adsdk/lib/PtgSDKConfig;Lcom/ptg/adsdk/lib/PtgAdSdk$Callback;[Lcom/ptg/adsdk/lib/provider/PtgAdNative;)V`
- `Lcom/ptg/adsdk/lib/PtgAdSdk;->isInitialized()Z`

### Noah 超级汇川（阿里系 UC）
- 类：`Lcom/noah/api/NoahSdk;`
- `Lcom/noah/api/NoahSdk;->init(Landroid/app/Application;Lcom/noah/api/NoahSdkConfig;Lcom/noah/api/GlobalConfig;)V`

### Smartdigimkt 酷盈
- 类：`com.smartdigimkt.sdk.api.SDMSDK`
- `Lcom/smartdigimkt/sdk/api/SDMSDK;->init(Landroid/content/Context;Lcom/smartdigimkt/sdk/api/SDMInitConfig;)V`

### Ubixnow 优比客思（即刻聚合，上海优比客思）
- 类：`Lcom/ubixnow/core/api/UMNAdManager;`
- `Lcom/ubixnow/core/api/UMNAdManager;->init(Landroid/content/Context;Lcom/ubixnow/core/api/UMNAdConfig;)V`
- `Lcom/ubixnow/core/api/UMNAdManager;->initSDK(Lcom/ubixnow/core/api/UMNAdConfig;)Z`

### 阿里妈妈 Tanx（阿里系）
- 类：`Lcom/alimm/tanx/ui/TanxSdk;`
- `Lcom/alimm/tanx/ui/TanxSdk;->init(Landroid/app/Application;Lcom/alimm/tanx/core/config/TanxConfig;Lcom/alimm/tanx/core/TanxInitListener;)V`

### Aggmoread 爱酷聚合
- 类：`Lcom/aggmoread/sdk/client/AMSdk;`
- `Lcom/aggmoread/sdk/client/AMSdk;->init(Landroid/content/Context;Lcom/aggmoread/sdk/client/AMAdConfig;)V`

### AnyThink / TopOn（塔酷 Taku）
- 类：`Lcom/anythink/core/api/ATSDK;`
- `Lcom/anythink/core/api/ATSDK;->init(Landroid/content/Context;Ljava/lang/String;Ljava/lang/String;)V`

### Moqi（未知）
- 类：`Lcom/moqi/sdk/MQSDK;`
- `Lcom/moqi/sdk/MQSDK;->initSdk(Landroid/app/Application;Ljava/lang/String;Ljava/lang/String;)V`

### TradPlus 世全网络聚合
- 类：`Lcom/tradplus/ads/open/TradPlusSdk;`、`Lcom/tradplus/ads/base/TradPlus;`
- `Lcom/tradplus/ads/open/TradPlusSdk;->initSdk(Landroid/content/Context;Ljava/lang/String;)V`
- `Lcom/tradplus/ads/base/TradPlus;->initSDK(Landroid/content/Context;Ljava/lang/String;)V`

### 谷歌 AdMob
- 类：`com.google.android.gms.ads.MobileAds`
- `Lcom/google/android/gms/ads/MobileAds;->initialize(Landroid/content/Context;)V`
- `Lcom/google/android/gms/ads/MobileAds;->initialize(Landroid/content/Context;Lcom/google/android/gms/ads/initialization/OnInitializationCompleteListener;)V`
- 注意：谷歌签名可能随时间推移更新失效，请以谷歌官方开发手册为准。

## 使用流程

1. 解包 APK（apktool/jadx），拿到 smali。
2. 用上表签名在 smali 中 grep 调用点（搜类名即可，如 `com/qq/e/comm/managers`）。
3. 从调用点向上回溯，找到聚合总开关初始化方法。
4. 只改总初始化一处（返回 0 / nop 调用），验证广告不再加载。
5. 签名不准时，去对应厂商广告开发手册核对最新初始化方法。
6. 遇到清单外厂商，按同样格式记录类名与 init 签名，接力更新本清单。
