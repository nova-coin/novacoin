# NovaCoin Android and UI Redesign Progress

## Current status
Android build support is complete and previously validated for ARM64 on a Xiaomi Mi 6 and x86_64 on the Windows `NovaCoin_API30` emulator. The current workstream is a presentation-only redesign for Android. The repository inspection and redesign plan are complete, and the main wallet shell presentation step has been implemented and built. The signed shell APK installed and launched on the x86_64 emulator without a fatal exception; the known non-fatal Qt `QMimeDatabase` warning remains.

## Architecture and UI findings
- Native application: Qt 5.15 **Widgets**, not QML. The UI is composed primarily of `.ui` Designer forms plus C++ widget classes under [`src/qt`](src/qt).
- Main shell: [`BitcoinGUI`](src/qt/bitcoingui.cpp:76) is a [`QMainWindow`](src/qt/bitcoingui.h:38) using [`QToolBar`](src/qt/bitcoingui.cpp:467), [`QMenuBar`](src/qt/bitcoingui.cpp:427), [`QStackedWidget`](src/qt/bitcoingui.cpp:203), and [`QStatusBar`](src/qt/bitcoingui.cpp:212).
- Main content: [`OverviewPage`](src/qt/overviewpage.ui:4) is a `.ui` form whose object names are consumed by [`OverviewPage::setBalance()`](src/qt/overviewpage.cpp:141), [`OverviewPage::setModel()`](src/qt/overviewpage.cpp:182), and related presentation slots.
- Other screens and dialogs are also Qt Widgets Designer forms, including send, receive/address book, transaction history, minting, options, RPC console, authentication, multisig, QR code, intro, and about screens.
- Build system: [`CMakeLists.txt`](CMakeLists.txt:35) enables `AUTOMOC`, `AUTORCC`, and `AUTOUIC`, finds Qt5 `Core`, `Widgets`, `Gui`, `Network`, and `LinguistTools`, and compiles the `.ui` forms listed in [`generic_sources`](CMakeLists.txt:109).
- Resources: [`bitcoin.qrc`](src/qt/bitcoin.qrc:1) packages icons, splash artwork, spinner, and translations. There is no QML module, QML resource, Material Controls dependency, or standalone QSS theme currently configured.
- Android packaging: Qt `androiddeployqt`/Gradle packages the Qt Widgets shared library. The deployment process and ABI-specific settings are documented in [`doc/build-android.md`](doc/build-android.md:1) and [`doc/build-android-ru.md`](doc/build-android-ru.md:1). No repository-level `android/` source directory or custom Android manifest/resources directory is present; deployment metadata is generated in the build directory.
- Business-logic boundary: wallet/client models, network, database, algorithms, and existing core signals/slots must remain unchanged. Redesign changes are limited to `.ui`, presentation styles, layout parameters, icons/resources, and narrowly scoped view-only sizing/style code where required for touch presentation.

## Android Material redesign plan — pending approval

### Phase 0 — guardrails and visual system
- [ ] Preserve all model classes, algorithms, network/database code, data queries, and existing signal/slot routing.
- [ ] Keep Qt Widgets and `.ui` forms; do not rewrite the application to QML without explicit approval.
- [ ] Establish a shared dark Material-inspired palette: deep application background, elevated surface cards, high-contrast primary text, muted secondary text, blue accent, semantic success/warning/error colors, and consistent 12–16px spacing.
- [ ] Define touch rules for the redesign: clickable controls at least 48x48 dp-equivalent, comfortable row heights, visible focus/pressed states, and no reliance on right-click or hover-only behavior.
- [ ] Replace fixed desktop assumptions with layouts, size policies, stretch factors, scroll areas, and relative sizing. Avoid new fixed window dimensions or pixel-coordinate positioning.

### Phase 1 — main wallet shell
- [x] Modernize [`BitcoinGUI`](src/qt/bitcoingui.cpp:76) presentation without changing its actions or navigation slots.
- [x] Remove the hard-coded startup `resize()` calls so the shell remains resizable and content-driven.
- [x] Apply the Android-only dark Material-inspired theme to the main window, menus, toolbar/navigation controls, status bar, progress indicator, and selected/pressed states.
- [x] Place the existing primary QAction toolbar in the bottom toolbar area on Android, retaining the existing actions, shortcuts, menu entries, and page switching behavior.
- [x] Build the Android x86_64 target, package/sign the shell APK, install it on `NovaCoin_API30`, and confirm the Qt activity is displayed without a fatal exception.

### Phase 2 — Overview / wallet home
- [ ] Redesign [`overviewpage.ui`](src/qt/overviewpage.ui:1) as a responsive vertical mobile layout with elevated balance and recent-transaction cards.
- [ ] Preserve every object name used by [`overviewpage.cpp`](src/qt/overviewpage.cpp:141), including balance labels, warning labels, transaction list, and transaction bindings.
- [ ] Use adaptive layout nesting and scrollable content so narrow portrait screens do not clip balance fields or recent transactions.
- [ ] Increase transaction row touch area and improve contrast without changing the transaction model, proxy, delegate semantics, or click signal.
- [ ] Build and validate the Overview-only step on the emulator before proceeding.

### Phase 3 — primary wallet workflows
- [ ] Redesign send coins and send-entry forms with stacked mobile fields, 48px controls, clear fee/amount hierarchy, and scrollable content.
- [ ] Redesign receive coins/address book and edit-address forms for touch selection, readable addresses, and safe copy/edit actions.
- [ ] Redesign transaction history and transaction details with mobile filters, readable rows, and touch-sized selection targets.
- [ ] Validate each screen separately and preserve existing model bindings and navigation signals.

### Phase 4 — wallet security and utility dialogs
- [ ] Redesign passphrase, second-authentication, sign/verify-message, multisig, QR code, and intro dialogs using responsive layouts and touch-sized actions.
- [ ] Redesign options/settings with mobile sections or scrollable grouped panels while preserving all option mappings and validation behavior.
- [ ] Redesign RPC console, about, and other utility screens with readable typography, safe scrolling, and Android-appropriate dialog sizing.
- [ ] Build and test each dialog after its individual presentation change.

### Phase 5 — shared polish, resources, and validation
- [ ] Add or update only presentation resources required by the theme, keeping existing semantic icon/action mappings.
- [ ] Consolidate repeated style declarations into a maintainable shared QSS/theme mechanism if compatible with the current build and without affecting business logic.
- [ ] Test portrait and landscape layouts at multiple Android screen sizes and density classes.
- [ ] Check touch targets, text contrast, keyboard/focus navigation, scrolling, clipping, and orientation changes.
- [ ] Run a final diff review to verify that only presentation-layer files and explicitly approved view sizing/style code changed.
- [ ] Record build, emulator, physical-device, known limitation, and validation results in this file.

## Completed
- Built the shell-only Android x86_64 target successfully after the presentation changes.
- Packaged and signed `novacoin-qt-x86_64-ui-shell-debug.apk` for local validation; installed and launched it on `emulator-5554`.
- Emulator logcat confirmed `org.qtproject.example.novacoin_qt/org.qtproject.qt5.android.bindings.QtActivity` was displayed with no fatal exception. The existing non-fatal `QMimeDatabase` warning remains.

- Inspected the project UI and Android structure: Qt 5.15 Widgets with `.ui` forms, CMake AUTOUIC/AUTORCC/AUTOMOC, generated `androiddeployqt` packaging, and no repository-level QML or Android source tree.
- Documented the approved full Android Material redesign plan in this file.
- Started the main shell presentation step in [`src/qt/bitcoingui.cpp`](src/qt/bitcoingui.cpp:95): removed fixed startup sizing, added an Android-only dark theme, and moved the existing primary action toolbar to the bottom toolbar area on Android without changing action routing.

## Completed
- Inspected repository and Git branches.
- Prepared WSL2 Ubuntu 22.04 Android build environment.
- Built ARM64 Android dependencies and Qt 5.15.19.
- Added Android-specific CMake and API compatibility handling in `CMakeLists.txt` and `src/net.cpp`.
- Produced and inspected the ARM64 APK at `D:/Projects/novacoin/novacoin-qt.apk`.
- Repaired and booted the Windows x86_64 emulator; ADB reports `emulator-5554 device`, boot complete, ABI `x86_64`.
- Confirmed the ARM64 APK fails on the x86_64 emulator with `INSTALL_FAILED_NO_MATCHING_ABIS`.
- Configured and built Qt 5.15.19 for Android x86_64; x86_64 Qt libraries are installed under `/opt/novacoin-deps/qt-5.15-android-x86_64`.
- Built x86_64 OpenSSL static libraries and headers under `/opt/novacoin-deps/x86_64-linux-android`.
- Built x86_64 liboqs with Falcon-512 support and installed its CMake package under `/opt/novacoin-deps/x86_64-linux-android`.
- Updated `src/falconkey.h` to include liboqs's Falcon-specific public header; current liboqs keeps the Falcon size macros in `sig_falcon.h` rather than exposing them through `oqs.h` alone.
- Built and installed x86_64 Boost 1.84.0 static libraries (system, filesystem, program_options, thread, chrono) under `/opt/novacoin-deps/x86_64-linux-android` using the Android NDK clang++ toolchain.
- Built and installed x86_64 Berkeley DB 18.1.40 C/C++ static libraries and headers under `/opt/novacoin-deps/x86_64-linux-android` using the Android NDK clang/clang++ toolchain.
- Completed x86_64 NovaCoin compilation through all 89 build steps; final linking exposed that the Berkeley DB static C++ archive was built without position-independent code.
- Rebuilt x86_64 Berkeley DB C/C++ static libraries with `-fPIC` and reinstalled them into `/opt/novacoin-deps/x86_64-linux-android`.
- Linked the x86_64 NovaCoin shared library successfully at `/opt/novacoin-build-x86_64/android-build/libs/x86_64/libnovacoin-qt_x86_64.so`.
- Started x86_64 CMake configuration; Qt Linguist/QML packaging from the custom Qt install was incomplete, so unused `Qml` was removed from the required Qt components in `CMakeLists.txt`.
- Generated and packaged the x86_64 APK with `androiddeployqt`/Gradle; the unsigned artifact is `novacoin-qt-x86_64-unsigned.apk` and contains `lib/x86_64/libnovacoin-qt_x86_64.so` plus matching Qt libraries.
- Added reproducible Android build and packaging instructions in `doc/build-android.md`, including ABI-specific dependencies, PIC requirements, deployment settings, emulator validation, and ARM64 device validation.
- Signed the x86_64 APK with a local debug keystore as `D:/Projects/novacoin/novacoin-qt-x86_64-debug.apk`, installed it on `emulator-5554`, launched package `org.qtproject.example.novacoin_qt`, and confirmed the activity was displayed without fatal startup errors in logcat.
- User manually installed and tested `D:/Projects/novacoin/novacoin-qt.apk` on a Xiaomi Mi 6; the ARM64 application launched successfully and the device test passed.

## Remaining checklist
- [x] Rebuild Berkeley DB x86_64 C/C++ static libraries with `CFLAGS`/`CXXFLAGS` including `-fPIC`, reinstall them, and relink NovaCoin.
- [x] Build x86_64-compatible native dependencies (LevelDB, IXWebSocket, libqrencode as required; these are built by NovaCoin's CMake project).
- [x] Configure and build NovaCoin with `ANDROID_ABI=x86_64` against the x86_64 Qt/dependency prefix.
- [x] Package and verify the x86_64 APK; copied unsigned artifact to `D:/Projects/novacoin/novacoin-qt-x86_64-unsigned.apk` and verified `lib/x86_64` contents.
- [x] Install and launch the x86_64 APK on `NovaCoin_API30`; collect initial logcat/runtime results.
- [x] Connect and test the ARM64 APK on Xiaomi Mi 6 / Android 9 (manual user test passed).
- [x] Add/update `doc/build-android.md` with reproducible English build instructions.
- [x] Add `doc/build-android-ru.md` with the corresponding Russian build instructions.
- [x] Commit Android build support separately from future UI/appearance changes (`587f08d0`, `Add Android build support and documentation`).

## Pull request\n- Presentation changes committed as `752af57b` (`Redesign Android wallet UI`).\n- Branch `android-ui-redesign` pushed to `origin`.\n- Pull request created against `nova-coin/novacoin` `master`: https://github.com/nova-coin/novacoin/pull/1\n\n## Known issues and decisions
- The current x86_64 liboqs install stores Falcon-512 size macros in `oqs/sig_falcon.h`; `src/falconkey.h` now includes that header explicitly. The algorithm constants remain unchanged, preserving the existing serialized key sizes.
- Qt x86_64 installation lacks the QML module libraries; NovaCoin does not reference QML targets, so the top-level `find_package(Qt5 ...)` no longer requests `Qml`.
- Berkeley DB x86_64 was configured with `--host=x86_64-linux-android`, static libraries, and C++ support; executable utility targets were produced but are not intended for the APK. The first build used `CFLAGS='-O3'` without `-fPIC`, causing `R_X86_64_PC32` relocation errors; rebuilding with `-fPIC` fixed the link.
- The generated deployment settings initially had an empty architecture map and pointed `sdk` at the NDK. For packaging, the x86_64 architecture entry was added and the SDK path corrected to `/opt/android/sdk`; this was a generated build artifact, not a repository source change.
- The first APK was unsigned and Android rejected it with `INSTALL_PARSE_FAILED_NO_CERTIFICATES`; signing with the local debug keystore resolved installation. The APK is for local validation only, not release distribution.
- Initial emulator logcat shows Qt warning `QMimeDatabase: Error loading internal MIME data` / premature end of XML; the app activity still displayed and no fatal exception appeared in the sampled logs.
- Boost x86_64 was built with B2 toolset `gcc-android`, pointing to NDK `x86_64-linux-android21-clang++`; the generated static archives are Android-targeted despite the toolset label.
- Do not attempt to install the ARM64 APK on the x86_64 emulator.
- Changing only `ANDROID_ABI` is insufficient; every native dependency and Qt library must match x86_64.
- The Windows emulator requires an explicit system image path: `-sysdir D:\Android\Sdk\system-images\android-30\default\x86_64`.
- The old Windows Android tooling directories are not trusted; WSL2 is the build environment.
- The focused Android source diff is small when ignoring line-ending normalization: `CMakeLists.txt` has 17 added/5 removed lines, `src/falconkey.h` adds one include, and `src/net.cpp` has one guarded compatibility change. The apparent large raw diff is due to existing CRLF/LF normalization.
- The current Git worktree also contains many pre-existing modifications outside the focused Android changes; these must not be mixed into the Android infrastructure commit.
- `PROGRESS.md` is maintained in the NovaCoin repository root as the project status record.
- ARM64 runtime validation is confirmed by the user's manual Xiaomi Mi 6 test; no device-side logs were collected by the build environment.
- Build documentation is available in English at `doc/build-android.md` and Russian at `doc/build-android-ru.md`; both describe the verified WSL2, x86_64 emulator, and generic Android device workflows, including Android 5.0/API 21 minimum, 64-bit ABI requirements, and minimum memory/storage guidance.
- Repository review completed for the focused Android infrastructure set: `CMakeLists.txt`, `src/falconkey.h`, `src/net.cpp`, `doc/build-android.md`, `doc/build-android-ru.md`, and `PROGRESS.md`. Numerous other worktree changes and generated APK/log artifacts remain unrelated and must not be included in the infrastructure commit.
- Android infrastructure was committed separately as `587f08d0` (`Add Android build support and documentation`). UI changes and unrelated generated artifacts remain outside that commit.

