## （2022.05.22 記載）gradle buildが動かない場合

* 事象
以下メッセージが表示されて、buildが失敗する
```
Starting Gradle Daemon...
Gradle Daemon started in 6 s 937 ms
> Task :compileJava FAILED

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':compileJava'.
> Could not resolve all dependencies for configuration ':detachedConfiguration1'.
   > Could not resolve org.springframework.boot:spring-boot-dependencies:2.5.0.
     Required by:
         project :
      > Could not resolve org.springframework.boot:spring-boot-dependencies:2.5.0.
         > Could not get resource 'https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/2.5.0/spring-boot-dependencies-2.5.0.pom'.
            > Could not HEAD 'https://repo.maven.apache.org/maven2/org/springframework/boot/spring-boot-dependencies/2.5.0/spring-boot-dependencies-2.5.0.pom'.
               > The server may not support the client's requested TLS protocol versions: (TLSv1.2, TLSv1.3). You may need to configure the client to allow other protocols to be used. See: https://docs.gradle.org/7.0.2/userguide/build_environment.html#gradle_system_properties
                  > PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output. Run with --scan to get full insights.

* Get more help at https://help.gradle.org

BUILD FAILED in 26s
```
※研究用端末でのみ発生している（家の端末などでは発生しないので、ネットワーク証明書関連の問題と思われる）

* 対策
  * いったん臨時対応
    * IntelliJの「ファイル」→「設定」→「外観＆振る舞い」→「システム設定」→「HTTPプロキシー」→右側パネルで「プロキシ設定を自動検出」を選ぶ（自動構成URLとかは空白で）
    * 初回のみbuild.gradleの
     ```
        repositories {
	    mavenCentral()
        }
     ```
     を  
     ```
        repositories {
	    maven { url = "https://repo.maven.apache.org/maven2" }
	    maven { url = "https://jcenter.bintray.com" }
        }
     ```
     に変更して試して実行
     ※このbuild.gradleはローカルとし、developブランチなどにコミットプッシュしないでください
 * 恒久
    * gradle or Maven or IntelliJ経由でhttps接続ができるように設定方法を調査・対応する