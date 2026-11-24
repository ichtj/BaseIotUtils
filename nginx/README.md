# Nginx Android Library

`:nginx` 提供 `com.ichtj.nginx.NginxController`，不依赖工具页或 `:BaseIotUtils`。宿主可从 API 19 安装；随库提供的可执行文件仅支持 Android 11（API 30）以上（含 30）的 `armeabi-v7a` 和 `arm64-v8a`。版本与 SHA-256 见 [构建清单](nginx-build-info.json)。

## 接入

```groovy
dependencies { implementation project(':nginx') }
android {
    packagingOptions {
        jniLibs {
            useLegacyPackaging = true
            keepDebugSymbols += ['**/libnginx.so']
        }
    }
}
```

这是通过 `ProcessBuilder` 启动的 PIE 程序，不是 JNI。最终 APK 必须将它解包到 `nativeLibraryDir`，不要调用 `System.loadLibrary()`。`INTERNET` 权限随库合并。健康检查访问 `http://127.0.0.1`；禁用明文 HTTP 的宿主须将该地址加入已有的网络安全配置，不必全局开放明文。参见 [app 的配置](../app/src/main/res/xml/nginx_network_security_config.xml)。

## 会话

```java
// listener 实现 NginxController.Listener；状态和日志均在主线程回调。
NginxController nginx = new NginxController(context, listener); // 本机，8080
nginx.execute(NginxController.Action.PREPARE);
// 收到 ready && !busy 后，在需要启动时调用：
// nginx.execute(NginxController.Action.START);
```

需要同一局域网的其他设备访问时，使用 `new NginxController(context, listener, 8080, NginxController.Access.LAN)`。内置配置会监听所有 IPv4 接口，对端使用 `http://设备局域网IP:8080/`。`getLocalUrl()` 始终返回本机地址。显式传入自定义原生配置时，以该配置的 `listen` 为准。

每个控制器管理一个独立会话。通过 `execute` 异步提交 `START`、`STOP`、`RELOAD`、`CHECK`、`VERSION` 或 `LOGS`，通过 `executeCommand` 传入可信的 Nginx 参数（不经过 shell）。返回 `true` 表示已接收，不等于执行成功；通过回调或 `getState()` 读取 `status`、`error` 和 `feedback`。启动前先完成 `PREPARE`，设备或打包不受支持时会报告错误。

宿主决定会话生命周期：需要取消启动并停止服务时调用 `suspend()`；`resume()` 允许后续手动启动，不会自动重启。用完调用 `release()` 终止本会话并异步清理私有文件。库不注册 Activity 或后台 Service。
