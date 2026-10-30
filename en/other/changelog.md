---
layout: doc
aside: false
---
# ChangeLog

## [5.4.0](https://github.com/future0923/debug-tools/compare/v5.3.1...v5.4.0) (2026-10-30)

- [#228](https://github.com/future0923/debug-tools/issues/228) - Added MapStruct hot reload support
- [#325](https://github.com/future0923/debug-tools/issues/325) - Added hot reload support for Spring Boot 4+ and Jackson 3+
- Improved connections to Kubernetes applications by [@gofreehj](https://github.com/gofreehj)

## [5.3.1](https://github.com/future0923/debug-tools/compare/v5.3.0...v5.3.1) (2026-10-20)

- Fixed a hot reload error when Thymeleaf is not a dependency
- [#314](https://github.com/future0923/debug-tools/issues/314) - Fixed configuration not being passed when attaching
- [#321](https://github.com/future0923/debug-tools/issues/321) - Fixed plugin installation failures in IntelliJ IDEA 2023.3
- Added more MCP methods

## [5.3.0](https://github.com/future0923/debug-tools/compare/v5.2.0...v5.3.0) (2026-10-08)

- Added Freemarker hot reload support
- Added Thymeleaf hot reload support
- Added support for reloading non-Java files into the resources class loader
- Added Groovy script breakpoint debugging in Debug mode
- Added more MCP methods

## [5.2.1](https://github.com/future0923/debug-tools/compare/v5.2.0...v5.2.1) (2026-09-22)

- Added support for connecting to Kubernetes applications by [@gofreehj](https://github.com/gofreehj)
- Fixed an IDEA freeze caused by the EDT waiting for a lock when structural change notifications were triggered during PSI write operations by [@zhouxufu](https://github.com/zhouxufu)
- Fixed JSONArray deserialization failures during method invocation by [@wangqiqi95](https://github.com/wangqiqi95)
- [#316](https://github.com/future0923/debug-tools/issues/316) - Fixed ClassLoader contamination in nested Spring Boot environments by [@gofreehj](https://github.com/gofreehj)
- [#313](https://github.com/future0923/debug-tools/issues/313) - Fixed intermittent `Invalid bound statement` errors for XML mapper methods after hot reload by [@ayuayue](https://github.com/ayuayue)
- Fixed hot reload startup failures in Spring applications without a MyBatis dependency
- [#315](https://github.com/future0923/debug-tools/issues/315) - Fixed startup failures when the Logback connection pool returned a null Statement

## [5.2.0](https://github.com/future0923/debug-tools/compare/v5.1.0...v5.2.0) (2026-08-24)

- Added Forest hot reload support by [@wangqiqi95](https://github.com/wangqiqi95)
- Significantly improved HTTP URL search response speed
- Improved the auto-attach ready indicator when multiple projects start simultaneously
- [#299](https://github.com/future0923/debug-tools/issues/299) - Added zooming and bidirectional docking to the method invocation page
- [#300](https://github.com/future0923/debug-tools/issues/300) - Added one-click cURL copying for method invocations and HTTP requests
- Adapted MCP tool descriptors for IntelliJ IDEA 2026.2+
- [#265](https://github.com/future0923/debug-tools/issues/265) - Added JAX-RS URL search support
- [#298](https://github.com/future0923/debug-tools/issues/298) - Added GBase database support to SQL printing by [@ayuayue](https://github.com/ayuayue)
- Added support for `@FeignClient` annotation configuration when scanning URLs by [@javalover123](https://github.com/javalover123)
- [#302](https://github.com/future0923/debug-tools/issues/302) - Added stored procedure support to SQL printing by [@javalover123](https://github.com/javalover123)
- [#304](https://github.com/future0923/debug-tools/issues/304) - Preserved `/* block comments */` when the SQL print format is set to `Compress` by [@javalover123](https://github.com/javalover123)
- [#297](https://github.com/future0923/debug-tools/issues/297) - Fixed the full request URL not being visible and mouse-wheel scrolling not working under Actual Request in invocation history and HTTP debugging by [@wangqiqi95](https://github.com/wangqiqi95)

## [5.1.0](https://github.com/future0923/debug-tools/compare/v5.0.1...v5.1.0) (2026-07-13)

- Added support for converting Controller method invocations to HTTP requests
- Integrated with IDEA MCP and added MCP tools for Java method invocation and hot reload
- Improved the method Header UI and interaction experience
- [#265](https://github.com/future0923/debug-tools/issues/265) - Added JAX-RS annotation support to URL search
- Fixed an error when searching before the main class module index is ready
- Fixed search not working in tree mode on the invocation history page
- [#281](https://github.com/future0923/debug-tools/issues/281) - Fixed configuration lookup failures in multi-environment projects
- [#292](https://github.com/future0923/debug-tools/issues/292) - Fixed method invocation failures with newer Sa-Token versions
- [#293](https://github.com/future0923/debug-tools/issues/293) - Fixed Spring features becoming unavailable when Spring information was requested too soon after attaching
- [#294](https://github.com/future0923/debug-tools/issues/294) - Fixed an occasional Spring Boot startup deadlock when SQL printing was enabled, by [@C.](https://github.com/suntaoSCB)

## [5.0.1](https://github.com/future0923/debug-tools/compare/v5.0.0...v5.0.1) (2026-06-21)

- Added completion for class-type parameters in method invocation.
- Invocation history supports viewing execution results as JSON.
- Added module and project information to the application info shown on hover.
- Optimized the hot deployment and settings home page styles.
- [#285](https://github.com/future0923/debug-tools/issues/285) - HTTP method search supports request method prefix filtering.
- [#280](https://github.com/future0923/debug-tools/issues/280) - Fixed a bug where SQL history was shared between multiple applications with the same name.
- [#282](https://github.com/future0923/debug-tools/issues/282) - Fixed a bug where restarting an application with auto attach enabled cleared the filled application attachment information.
- [#283](https://github.com/future0923/debug-tools/issues/283) - Fixed a bug where method invocation failed when the `RequestContextHolder` class did not exist.
- [#284](https://github.com/future0923/debug-tools/issues/284) - Fixed a bug where invocation history stayed loading forever for methods that could not be found.
- [#287](https://github.com/future0923/debug-tools/issues/287) - Fixed a bug where re-executing a method from invocation records failed after restarting the project.

## [5.0.0](https://github.com/future0923/debug-tools/compare/v4.6.1...v5.0.0) (2026-06-09)

- Refactored the plugin with a redesigned UI and significantly improved interactions
- Added support for attaching to multiple applications and using all features across them simultaneously
- Added module and project information to the application list and improved discovery of Java applications that the jps command cannot detect
- [#269](https://github.com/future0923/debug-tools/issues/269) - Added completion and other hints to the JSON editor, header inputs, and other fields
- [#279](https://github.com/future0923/debug-tools/issues/279) - Added support for displaying Publisher, Mono, Flux, and SSE responses for smoother AI method debugging
- [#273](https://github.com/future0923/debug-tools/issues/273) - Added full support for record classes
  - Hot reload supports record types
  - Method invocation supports record parameters
  - Method invocation supports viewing record return values in JSON and Debug modes
- Added full support for launching applications with IDEA's Shorten command line setting set to classpath file
  - [#267](https://github.com/future0923/debug-tools/issues/267) - Applications can be detected in the attach list
  - [#277](https://github.com/future0923/debug-tools/issues/277) - SQL printing can be enabled without launching with hot reload
  - [#278](https://github.com/future0923/debug-tools/issues/278) - Methods can be invoked without launching with hot reload
  - The default class loader is selected automatically
  - Resource files can also be found using `ClassLoader.getSystemResourceAsStream("")`
- [#260](https://github.com/future0923/debug-tools/issues/260) - Added support for viewing method return values in invocation history
- [#264](https://github.com/future0923/debug-tools/issues/264) - Changed settings to global storage
- [#271](https://github.com/future0923/debug-tools/issues/271) - Added support for xxl-job 3+
- [#268](https://github.com/future0923/debug-tools/issues/268) - Added support for deserializing Hutool JSONObject parameters during method invocation
- [#253](https://github.com/future0923/debug-tools/issues/253) - Added support for nested file and MultipartFile parameters during method invocation
- [#266](https://github.com/future0923/debug-tools/issues/266) - Fixed memory leaks
- Fixed various EDT threading errors in IntelliJ IDEA 2026.1+

## [4.6.1](https://github.com/future0923/debug-tools/compare/v4.6.0...v4.6.1) (2026-04-07)

- Changed to asynchronous class loader retrieval to avoid delays blocking the main IntelliJ IDEA UI process when the application appears to freeze.
- Added support for Spring Boot 2 WebFlux request headers.
- [#254](https://github.com/future0923/debug-tools/issues/254) - Added support for Spring Boot 3 request context and header addition.
- [#231](https://github.com/future0923/debug-tools/issues/231) - Added support for replacing numeric PathVariable information in URLs with {} for search matching.
- [#255](https://github.com/future0923/debug-tools/issues/255) - Fixed a bug where SQL printing configuration could not be modified.
- [#258](https://github.com/future0923/debug-tools/issues/258) - Ignored the Gradle daemon when retrieving the JVM list. 
- [#256](https://github.com/future0923/debug-tools/issues/256) [#259](https://github.com/future0923/debug-tools/issues/259) - Fixed the method call icon in IDEA 2026.1 from being hovered over the mouse to being permanently displayed in the header.
- [#257](https://github.com/future0923/debug-tools/issues/257) - Fixed a bug in IDEA 2026.1 where the call window would throw an error when retrieving class information.
- [#261](https://github.com/future0923/debug-tools/issues/261) - Fixed a bug in IDEA 2026.1 where the call window would throw an error when retrieving method information.
- Fixed a bug in IntelliJ IDEA 2026.1 that caused an error when searching URLs.
- [#262](https://github.com/future0923/debug-tools/issues/262) - Fixed a bug where attaching occasionally failed when switching projects.

## [4.6.0](https://github.com/future0923/debug-tools/compare/v4.5.3...v4.6.0) (2026-03-25)

- Refactored the communication module to ensure that simultaneous calls to multiple methods, hot deployment, and Groovy operations do not interfere with each other.
- Refactored the settings page UI.
- [#197](https://github.com/future0923/debug-tools/issues/197) - Added the ability to hot-reload and disable specified plugins by [@fat-huhu](https://github.com/fat-huhu)
- [#236](https://github.com/future0923/debug-tools/issues/236) - Fixed a bug where older versions of Spring Boot could not hot-reload a single @RequestParam annotation by [@wangqiqi95](https://github.com/wangqiqi95)
- [#240](https://github.com/future0923/debug-tools/issues/240) - Fixed a bug where EasyExcel would return a null pointer when setting setHeadRowNumber(0) during hot reload startup by [@wangqiqi95](https://github.com/wangqiqi95)
- [#249](https://github.com/future0923/debug-tools/issues/249) - Fixed a bug where switching JDK on the M chip in macOS would occasionally fail
- [#249](https://github.com/future0923/debug-tools/issues/249) - Fixed a bug in IntelliJ IDEA 2025.3.3+ where 'attach failed: Failed to load agent library: 0' by [@wangqiqi95](https://github.com/wangqiqi95)
- [#238](https://github.com/future0923/debug-tools/issues/238) - Fixed a bug where selecting a single letter in command style switching would cause an error by [@ayuayue](https://github.com/ayuayue)

## [4.5.3](https://github.com/future0923/debug-tools/compare/v4.5.2...v4.5.3) (2026-02-03)

- [#200](https://github.com/future0923/debug-tools/issues/200) - Fixed a bug where PostgreSQL placeholder variables were not replaced by [@wangqiqi95](https://github.com/wangqiqi95)
- [#205](https://github.com/future0923/debug-tools/issues/205) - Added support for converting enumeration parameters of array and generic collection types by [@ayuayue](https://github.com/ayuayue)
- [#210](https://github.com/future0923/debug-tools/issues/210) - Added support for hot reloading of the @RequestParam annotation
- [#212](https://github.com/future0923/debug-tools/issues/212) - Added support for regular expression filtering packages and statements in SQL printing by [@wangqiqi95](https://github.com/wangqiqi95)
- [#214](https://github.com/future0923/debug-tools/issues/214) - Optimized search URL speed by [@wangqiqi95](https://github.com/wangqiqi95)
- [#218](https://github.com/future0923/debug-tools/issues/218) - Optimized message sending to avoid blocking the IDEA UI process
- [#219](https://github.com/future0923/debug-tools/issues/219) - Fixed an occasional NPE bug when switching to a new project
- [#226](https://github.com/future0923/debug-tools/issues/226) - Optimized the JVM list retrieval and Attach functions to avoid blocking the UI thread.
- [#230](https://github.com/future0923/debug-tools/issues/230) - Optimized quick debug time type to support more formats and automatic conversion by [@ayuayue](https://github.com/ayuayue)

## [4.5.2](https://github.com/future0923/debug-tools/compare/v4.5.1...v4.5.2) (2026-01-15)

- [#185](https://github.com/future0923/debug-tools/issues/185) - Add configuration for hot reload to retain static variables of class using runtime data.
- [#186](https://github.com/future0923/debug-tools/issues/186) - Fixed a bug where JdbcTemplate could not print SQL by [@wangqiqi95](https://github.com/wangqiqi95)
- [#187](https://github.com/future0923/debug-tools/issues/187) - Fixed a bug where hot deployment of local compilation of VFS would result in a deadlock during synchronous refresh. [#190](https://github.com/future0923/debug-tools/issues/190) - Fixed a bug where OpenFeign projects would not start without Mybatis.
- [#190](https://github.com/future0923/debug-tools/issues/190) - Fixed a bug where OpenFeign projects would not start without Mybatis.
- [#191](https://github.com/future0923/debug-tools/issues/191) - Fixed a bug where dylib would not reload when switching between JDK 8 and JDK 17 on macOS by [@wangqiqi95](https://github.com/wangqiqi95)
- [#196](https://github.com/future0923/debug-tools/issues/196) - Fixed a bug where SQL could not be formatted when using ServerPreparedStatement.
- [#198](https://github.com/future0923/debug-tools/issues/198) - Fixed a bug where searching URLs could not recognize controller annotations inserted into custom annotations by [@wangqiqi95](https://github.com/wangqiqi95) [@wangqiqi95](https://github.com/wangqiqi95)
- [#202](https://github.com/future0923/debug-tools/issues/202) - Optimized the search URL return style, added a double shift option to display the search URL by [@wangqiqi95](https://github.com/wangqiqi95)

## [4.5.1](https://github.com/future0923/debug-tools/compare/v4.5.0...v4.5.1) (2026-01-06)

- [#180](https://github.com/future0923/debug-tools/issues/180) - Added support for file array type parameters when calling Java methods by [@ayuayue](https://github.com/ayuayue)
- Fixed a bug where OpenFeign and Spring class conflicts caused Spring projects to fail to recognize hot reload.

## [4.5.0](https://github.com/future0923/debug-tools/compare/v4.4.4...v4.5.0) (2025-12-22)

- [#166](https://github.com/future0923/debug-tools/issues/166) - Added support for OpenFeign for hot reload/hot deployment
- [#164](https://github.com/future0923/debug-tools/issues/164) - Added log level control by [@wangqiqi95](https://github.com/wangqiqi95)
- [#167](https://github.com/future0923/debug-tools/issues/167) - Fixed a bug in DM8 that caused a null pointer exception when printing SQL by [@wangqiqi95](https://github.com/wangqiqi95)
- [#170](https://github.com/future0923/debug-tools/issues/170) - Fixed a bug where breakpoint markers didn't update promptly when starting with the DebugTools executor.
- [#172](https://github.com/future0923/debug-tools/issues/172) - Fixed a bug where starting two applications simultaneously on Windows would display DLL file usage, by [@ayuayue](https://github.com/ayuayue)
- Optimized the hot reload lock mechanism for MyBatis and MyBatisPlus.
- Fixed a bug where hot reload of anonymous inner classes occasionally caused JVM crashes.

## [4.4.4](https://github.com/future0923/debug-tools/compare/v4.4.3...v4.4.4) (2025-11-24)

- [#71](https://github.com/future0923/debug-tools/issues/71) - Added dynamic control over SQL printing configuration
- [#154](https://github.com/future0923/debug-tools/pull/154) - Added a semicolon at the end of printed SQL by [@javalover123](https://github.com/javalover123)
- [#158](https://github.com/future0923/debug-tools/issues/158) - Optimized MethodAround execution performance
- [#155](https://github.com/future0923/debug-tools/issues/155) - Fixed a bug where MyBatis hot reload failed when MyBatis and MyBatisPlus were used together by [@ruhengChen](https://github.com/ruhengChen)
- [#160](https://github.com/future0923/debug-tools/issues/160) - Fixed a bug where Spring annotation values were null when scanning URLs
- [#161](https://github.com/future0923/debug-tools/issues/161) - Fixed a bug where hot reload failed to start after inheriting the GenericFilterBean class

## [4.4.3](https://github.com/future0923/debug-tools/compare/v4.4.2...v4.4.3) (2025-11-03)

- [#150](https://github.com/future0923/debug-tools/issues/150) - Supports JDK 25 hot reload
- [#151](https://github.com/future0923/debug-tools/issues/151) - View call results configuration changes via JSON
- [#149](https://github.com/future0923/debug-tools/issues/149) - Optimize the debug window
- [#153](https://github.com/future0923/debug-tools/issues/153) - Fixed a bug where only one instance of the same URL could be used across different modules
- [#152](https://github.com/future0923/debug-tools/issues/152) - Fixed a bug where classes could not be found during the second remote compilation after hot deployment of the same class

## [4.4.2](https://github.com/future0923/debug-tools/compare/v4.4.1...v4.4.2) (2025-10-15)

- [#142](https://github.com/future0923/debug-tools/issues/142) - Supports switching naming formats
- [#139](https://github.com/future0923/debug-tools/issues/139) - Supports configuring whether to search for URLs in dependent JARs
- [#148](https://github.com/future0923/debug-tools/issues/148) - Supports configuring whether to enable method call logging
- [#144](https://github.com/future0923/debug-tools/issues/144) - Fixed a bug causing Spring's BeanCopier hot reload to fail
- [#136](https://github.com/future0923/debug-tools/issues/136) - Fixed a bug where single quotes were not escaped when printing SQL, causing SQL print failure. By [@fat-huhu](https://github.com/fat-huhu)
- [#137](https://github.com/future0923/debug-tools/issues/137) - Fixed a bug where the order of SQL statements was disrupted when reading from EasyExcel without adding @ExcelIgnore. By [@wangqiqi95](https://github.com/wangqiqi95)

## [4.4.1](https://github.com/future0923/debug-tools/compare/v4.4.0...v4.4.1) (2025-09-29)

- Fixed an issue where the ToolWindow occasionally returned null when switching projects.
- [#127](https://github.com/future0923/debug-tools/issues/127) - Optimized hot deployment file scanning and local compilation performance.
- [#131](https://github.com/future0923/debug-tools/issues/131) - Optimized the display of contextName information during Tomcat class loading by [@iwillmissu](https://github.com/iwillmissu)
- [#129](https://github.com/future0923/debug-tools/issues/129) - Fixed a bug where calling history list operations would block the UI process.
- [#35](https://github.com/future0923/debug-tools/issues/35) - Fixed occasional hot reload failure of Jackson when returning Spring data.
- [#130](https://github.com/future0923/debug-tools/issues/130) - Fixed a bug where hot reload of entity changes to the resultType in MyBatis XML did not take effect.
- [#134](https://github.com/future0923/debug-tools/issues/134) - Fixed a bug where resource file monitoring failed when a resource folder contained only one file and was hot-reloaded simultaneously with a class file.
- [#135](https://github.com/future0923/debug-tools/issues/135) - Fixed a bug where controller reload failed in Spring Boot 2.0.x and Spring MVC 5.0.x.

## [4.4.0](https://github.com/future0923/debug-tools/compare/v4.3.1...v4.4.0) (2025-09-18)

- Support for viewing call log information
- Display the name of the currently attached application in the call parameters window/response information window
- Support for classpath file mode for shortened command lines
- Optimized URL search response speed
- Fixed a bug where Spring interface listeners could not receive events
- Fixed a bug where ReflectUtil in earlier versions of HuTool could not find the getMethodsDirectly method

## [4.3.1](https://github.com/future0923/debug-tools/compare/v4.3.0...4.3.1) (2025-09-03)

- Hot deployment supports files in the resource directory
- Hot deployment supports MyBatis XML files
- debug-tools-boot supports passing the process ID as the PID parameter
- Fixed a bug where EasyExcel export styles were lost during hot reload by [@wangqiqi95](https://github.com/wangqiqi95)
- Fixed a bug where hot deployment failed in Spring Boot 3.4.5

## [4.3.0](https://github.com/future0923/debug-tools/compare/v4.2.0...4.3.0) (2025-08-25)

- Added pre- and post-scripts for calling methods
- Added a double-click/right-click menu to zoom in on SQL statements in trace mode
- Internationalization (English/Chinese) by [@ayuayue](https://github.com/ayuayue)
- Printing SQL statements supports the DAMO database by [@wangqiqi95](https://github.com/wangqiqi95)
- Toggle on and off whether to display the call method button when hovering the mouse over the line by [@wangqiqi95](https://github.com/wangqiqi95)
- JDK 11 plugin now supports only JBR 11 and no longer supports TRAVA 11
- Spring Boot DevTools projects now use the RestartClassLoader class loader by default
- Fixed a bug where regex matching failed when passing escaped strings to the call method trace function
- Fixed a bug where dylib loading errors occurred on macOS on M chipsets by [@wangqiqi95](https://github.com/wangqiqi95) [@wangqiqi95](https://github.com/wangqiqi95)
- Fixed a bug causing MyBatis Plus 3.5.6 startup failure (by [@wangqiqi95](https://github.com/wangqiqi95))
- Fixed a bug causing hot reload failure in MyBatis Plus 3.5.11+
- Fixed a hot reload failure in mybatis-spring 3.0.4+
- Fixed a bug causing cglib bean startup failure in Spring Boot 3.4.5
- Fixed a bug causing debug-tools-boot to fail to attach due to an incorrect application name being retrieved during remote attachment.

## [4.2.0](https://github.com/future0923/debug-tools/compare/v4.1.2...v4.2.0) (2025-08-08)

- Added a trace function to display the link duration when calling methods.
- Added a function to display the method call button when hovering the mouse over the line header.
- Added the ability to copy objects to JSON in the right-click menu of breakpoints. By [@ayuayue](https://github.com/ayuayue)
- Added the ability to print SQL history and save it to a file. By [@ayuayue](https://github.com/ayuayue)
- Adapted hot reload startup to the IDEA run/debug configurations. By [@loong95](https://github.com/loong95)
- Optimized the MyBatis mapper XML file recognition method. By [@loong95](https://github.com/loong95)
- Optimized the agent startup loading speed.
- Removed the Groovy Console button from the right-click menu.
- Removed the hot deploy button from the launcher and placed it in the ToolWindow.
- Fixed the bug in SQL print time type display by [@ayuayue](https://github.com/ayuayue)
- Fixed the bug in WSL2 causing XML hot reload failure by [@seahoe](https://github.com/seahoe)
- Fixed the bug in mybatis-spring 1.3.2 startup failures.
- Fixed the bug in dynamic-datasource 3+ startup failures.
- Fixed the bug in inner class constructors where the parent class's IoC property was null.

## [4.1.2](https://github.com/future0923/debug-tools/compare/v4.1.1...v4.1.2) (2025-07-15)

- Fixed the bug of dynamic-datasource4.2+ startup failure
- Fixed the bug of mybatis-spring2.0.2 startup failure
- Fixed the bug of fastjson2 high version not getting getKotlinConstructor method
- Fixed the bug of unable to switch class loader
- Fixed the bug of startup java.lang.NullPointerException: Cannot read field "string" because "utf" is null

## [4.1.1](https://github.com/future0923/debug-tools/compare/v4.1.0...v4.1.1) (2025-07-09)

- Add ToolWindow quick jump settings and document buttons by [@ayuayue](https://github.com/ayuayue)
- Add support for hot reload of JDK8 under MacOS aarch64 (M chip) [@yaoxinghuo](https://github.com/yaoxinghuo)
- Fix the bug that the project cannot be used under MacOS aarch64 (M chip) by [@yaoxinghuo](https://github.com/yaoxinghuo)
- Fix the bug that hot reload [dynamic-datasource](https://github.com/baomidou/dynamic-datasource) is invalid under 4.3+ by [@anweicloud](https://github.com/anweicloud)
- Fix hot reload [MyBatisPlus](https://baomidou.com/) 3.5.6+ lambdaQuery() failed to obtain when inheriting ServiceImpl
- Fixed the bug that oracle and sqlserver failed to print sql
- Fixed the bug that Spring Class information could not be found in Groovy
- Fixed the bug that the UI was stuck when viewing large json in the return result json mode

## [4.1.0](https://github.com/future0923/debug-tools/compare/v4.0.1...v4.1.0) (2025-06-27)

- Hot deployment supports modifying MyBatis Mapper files
- Hot deployment supports modifying MyBatis Plus Entity/Mapper files
- Hot reload supports [Solon](https://solon.noear.org/) applications
- Calling Java methods supports [Solon](https://solon.noear.org/) Bean methods
- Add remote connection configuration function by [@anweicloud](https://github.com/anweicloud)
- Add printing compression SQL option configuration (Pretty, Compress, No)
- Optimize the logic of calling static methods.
- Optimize the logic of automatic attachment startup application
- Optimize command execution logic
- Fixed the bug that SQL statements cannot be printed under Jdk21
- Fixed the bug of StackOverflowError when Jackson deserializes nested classes
- Fixed the bug that the list of attached project class loaders does not refresh when closing ToolWindow
- Fixed the bug that application attachment fails when only automatic attachment is enabled
- Fixed the bug that the status cannot be updated when the remote connection is disconnected
- Fixed the bug that the application project cannot be packaged under jdk21

## [4.0.1](https://github.com/future0923/debug-tools/compare/v4.0.0...v4.0.1) (2025-06-04)

- Fixed the bug that Exception in thread java.lang.UnsatisfiedLinkError: io.github.future0923.debug.tools.vm.VmTool.getInstances0(Ljava/lang/Class;I)[Ljava/lang/0bject; 的bug([#63](https://github.com/future0923/debug-tools/issues/63))

## [4.0.0](https://github.com/future0923/debug-tools/compare/v3.4.4...v4.0.0)(2025-06-03)

- Added hot deployment function to achieve hot update of remote application code in seconds.
- Added remote dynamic compilation function. When hot deploying and hot reloading, you can choose to compile the code with local Idea or dynamically compile the code with remote application.
- Added default class loader selection function, which allows you to select class loader when performing hot deployment, hot reload, and Groovy scripts
- Added [dynamic-datasource](https://github.com/baomidou/dynamic-datasource) dynamic data source `@DS` annotation hot reload ([#8](https://github.com/future0923/debug-tools/issues/8))
- Added [hutool](https://hutool.cn) hot reload([#48](https://github.com/future0923/debug-tools/issues/48))
- Added [Gson](https://github.com/google/gson) hot reload([#49](https://github.com/future0923/debug-tools/issues/49))
- Added [EasyExcel](https://github.com/alibaba/easyexcel) hot reload([#46](https://github.com/future0923/debug-tools/issues/46))
- Added [FastJson](https://github.com/alibaba/fastjson)、[FastJson2](https://github.com/alibaba/fastjson2) hot reload([#56](https://github.com/future0923/debug-tools/issues/56))
- Added [Jackson](https://github.com/FasterXML/jackson-databind) hot reload([#50](https://github.com/future0923/debug-tools/issues/50))
- Added [hibernate-validator](https://github.com/hibernate/hibernate-validator) hot reload([#60](https://github.com/future0923/debug-tools/issues/60))
- Refactor the calling method function, remote calling supports hot deployment of classes
- Supports calling internal class methods at more than two levels([#43](https://github.com/future0923/debug-tools/issues/43))
- Automatically attach the application launched in the current project([#58](https://github.com/future0923/debug-tools/issues/58))
- Optimized heartbeat logic
- Optimize http timeout
- Fixed the bug that RuntimeExceptionWithAttachments：Read access is allowed from inside read-action only([#38](https://github.com/future0923/debug-tools/issues/38)).

## [3.4.4](https://github.com/future0923/debug-tools/compare/v3.4.3...v3.4.4) (2025-04-22)

- Support IntelliJ IDEA 2025.1 version ([#37](https://github.com/future0923/debug-tools/issues/37)).

## [3.4.3](https://github.com/future0923/debug-tools/compare/v3.4.2...v3.4.3) (2025-04-01)

- Fixed the problem that there is only one Controller under the folder File renaming hot reload failed BUG ([#31](https://github.com/future0923/debug-tools/issues/31)).
- Modify JDK21 hot reload startup failure BUG ([#30](https://github.com/future0923/debug-tools/issues/30)).
- Modify WebFlux can not call BUG ([#29](https://github.com/future0923/debug-tools/issues/29)).

## [3.4.2](https://github.com/future0923/debug-tools/compare/v3.4.1...v3.4.2) (2025-03-17)

- Add button to trigger compilation XML File to trigger ([#21](https://github.com/future0923/debug-tools/issues/21)).
- Fix the bug that hot reload cannot be triggered when the Controller file is renamed ([#23](https://github.com/future0923/debug-tools/issues/23)).
- Fix the bug that failed to connect to the remote application ([#27](https://github.com/future0923/debug-tools/issues/27)).

## [3.4.1](https://github.com/future0923/debug-tools/compare/v3.4.0...v3.4.1) (2025-02-27)

- Fix ConcurrentModificationException when multiple MyBatis Mappers are hot reloaded BUG ([#20](https://github.com/future0923/debug-tools/issues/20)).

## [3.4.0](https://github.com/future0923/debug-tools/compare/v3.3.0...v3.4.0) (2025-02-20)

- Hot reload supports static variables, static final variables, and static code blocks ([#10](https://github.com/future0923/debug-tools/issues/10)).
- Hot reload supports Enum ([#10](https://github.com/future0923/debug-tools/issues/10))
- Fixed the bug that non-Bean classes cannot be called in Spring environment ([#16](https://github.com/future0923/debug-tools/issues/16)).

## [3.3.0](https://github.com/future0923/debug-tools/compare/v3.2.0...v3.3.0) (2025-02-11)

- Hot reload supports MyBatis Plus to add Entity, modify Entity, add Mapper, modify Mapper, add xml, modify xml.
- Hot reload supports MyBatis to add Mapper, modify Mapper, add xml, modify xml.
- Add the function of executing the last time through the default class loader ([#12](https://github.com/future0923/debug-tools/issues/12)).
- Fixed the bug that Maven commands cannot be executed when SQL printing is turned on ([#7](https://github.com/future0923/debug-tools/issues/7)).

## [3.2.0](https://github.com/future0923/debug-tools/compare/v3.1.2...v3.2.0) (2025-01-09)

- Added hot reload function to make the written code effective without restarting the application.

## [3.1.2](https://github.com/future0923/debug-tools/compare/v3.1.1...v3.1.2) (2024-12-30)

- Fix the bug that failed to remove ContextPath ([#3](https://github.com/future0923/debug-tools/issues/3)).
- Fix the bug that multiple projects share an additional button ([#4](https://github.com/future0923/debug-tools/issues/4)).

## [3.1.1](https://github.com/future0923/debug-tools/compare/v3.1.0...v3.1.1) (2024-12-18)

- ContextPath information can be removed when searching for http urls
- Fix the bug that domain names cannot be matched when there is no http(s)

## [3.1.0](https://github.com/future0923/debug-tools/compare/v3.0.1...v3.1.0) (2024-12-17)

- Added the function of searching http url.
- Fixed the bug that the default class loader cannot be obtained when Groovy is executed in remote application.
- Fixed the bug that DebugToolsClassLoader repeatedly loaded the AppClassLoader base package, causing an exception to be thrown when using DefaultClassLoader.
- Optimize log printing ([#2](https://github.com/future0923/debug-tools/issues/2))

## [3.0.1](https://github.com/future0923/debug-tools/compare/v3.0.0...v3.0.1) (2024-12-12)

- Support IntelliJ IDEA 2024.3 version.
- Fix the bug that Groovy cannot get the default class loader when executing in remote application.

## 3.0.0 (2024-11-01)

- Add the function of calling remote application methods.
- Add the function of selecting class loader when calling methods.

## 2.3.0 (2024-09-19)

- Add groovy console, which can quickly execute code through the target application
- Add debug mode to quickly copy name and value
- Add attach The application can disconnect and stop the service

## 2.2.0 (2024-08-28)

- Support toString, json, debug to view the return result
- Support console, debug to view the exception information
- Support org.springframework.web.multipart.MultipartFile type parameter input
- Optimize the plugin style
- Fix the recursive stack overflow exception when the parameters are nested

## 2.1.0 (2024-08-19)

- Support 2024.2 version
- Support calls in non-Spring environments
- Support passing xxl-job parameters
- Support more parameter passing
  - request (MockHttpServletRequest)
  - response (MockHttpServletResponse)
  - file (absolute path to File object)
  - class (class full name to Class object)
- Optimize the window parameter logic

## 2.0.1 (2024-08-09)

- Fixed the bug that the heartbeat is too short and causes the business execution to be interrupted
- Fixed the bug that the exception information is not printed completely

## 2.0.0 (2024-08-06)

- Added interactive logic to support the caller to view the execution results and error information.
- Fixed the bug that the SQL print display error is NULL.

## 1.2.1 (2024-06-13)

- Added cache cleaning logic
- Added the exception return information of failed execution
- Optimized the request header parameter input logic
- Fixed the bug that the batch operation cannot print SQL

## 1.2.0 (2024-06-07)

- Optimized the core library loading logic
- Added the function of printing SQL statements and time consumption
- Fixed the bug that the library loading failed under window

## 1.1.1 (2024-06-04)

- Added a custom class loader to separate the target application
- Fixed the StackOverflowError when the collection type BUG

## 1.1.0 (2024-05-30)

- Add call configuration information
- Add request header parameter passing

## 1.0.0 (2024-05-29)

- Can call any Java method and support parameter passing

## First line of code submission (2024-05-08)
