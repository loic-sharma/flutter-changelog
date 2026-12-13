# Flutter changelog

## flutter/flutter

### December 5, 2026 to December 11, 2026

148 commits.

* **[Muzammil Hussain](https://github.com/Muzammil-Bit)** &mdash; [web] Fix flashes when platform views are added or removed with multi-threaded Skwasm<br />
  <sub>[#196104](https://github.com/flutter/flutter/pull/196104) merged on December 11, 2026 &mdash; **Medium:** [22 comments](https://github.com/flutter/flutter/pull/196104) over 1 month, 379 additions and 23 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />
  <sub><details><summary>1 image...</summary><img width="1360" alt="Consecutive frames before and after the fix" src="https://github.com/user-attachments/assets/93c243d5-3575-4cb5-9c4a-4b310a8aa25d" /></details></sub>

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [flutter_tools] Bundle variable Roboto fallback font for --no-web-resources-cdn builds<br />
  <sub>[#197973](https://github.com/flutter/flutter/pull/197973) merged on December 8, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/197973) over 3 days, 22 additions and 27 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Ben Konyi](https://github.com/bkonyi)</sub><br />
  <sub><details><summary>1 image...</summary>![Offline variable Roboto weights w100-w900](https://github.com/user-attachments/assets/81d697cb-122a-413f-b512-7d9d72b33613)</details></sub>

* **[Ivan Salvatore](https://github.com/iv-re)** &mdash; [Impeller] Fix backdrop offset for layers with a fractional origin<br />
  <sub>[#197114](https://github.com/flutter/flutter/pull/197114) merged on December 10, 2026 &mdash; **Small:** [12 comments](https://github.com/flutter/flutter/pull/197114) over 2 weeks, 46 additions and 3 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [walley892](https://github.com/walley892), [gaaclarke](https://github.com/gaaclarke)</sub><br />
  <sub><details><summary>1 image...</summary><img width="840" height="460" alt="before-after" src="https://github.com/user-attachments/assets/1f592d17-a477-4cf8-9ade-2d74179400db" /></details></sub>

* **[Joel Winarske](https://github.com/jwinarske)** &mdash; [Impeller] Let embedders choose the layout of a Vulkan backing store<br />
  <sub>[#197558](https://github.com/flutter/flutter/pull/197558) merged on December 10, 2026 &mdash; **Large:** [46 comments](https://github.com/flutter/flutter/pull/197558) over 1 week, 712 additions and 102 deletions in 13 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Joel Winarske](https://github.com/jwinarske)** &mdash; [Impeller] Share Vulkan transient attachments through ContextVK<br />
  <sub>[#197557](https://github.com/flutter/flutter/pull/197557) merged on December 8, 2026 &mdash; **Large:** [40 comments](https://github.com/flutter/flutter/pull/197557) over 1 week, 742 additions and 40 deletions in 15 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[mmodh10](https://github.com/mmodh10)** &mdash; [engine] Ignore non-finite pointer positions in PointerDataPacketConverter<br />
  <sub>[#194973](https://github.com/flutter/flutter/pull/194973) merged on December 11, 2026 &mdash; **Large:** [75 comments](https://github.com/flutter/flutter/pull/194973) over 1 month, 560 additions and 16 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [jesswrd](https://github.com/jesswrd), [Matt Boetger](https://github.com/mboetger), [Gray Mackall](https://github.com/gmackall), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Andy Wolff](https://github.com/andywolff)** &mdash; [Impeller] Track Vulkan onscreen swapchain submissions in GpuSubmissionTracker<br />
  <sub>[#196832](https://github.com/flutter/flutter/pull/196832) merged on December 11, 2026 &mdash; **Large:** [23 comments](https://github.com/flutter/flutter/pull/196832) over 3 weeks, 763 additions and 118 deletions in 17 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Scope ColorFilter and ImageFilter saveLayer to affected canvases<br />
  <sub>[#197974](https://github.com/flutter/flutter/pull/197974) merged on December 8, 2026 &mdash; **Large:** [4 comments](https://github.com/flutter/flutter/pull/197974) over 3 days, 521 additions and 12 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />
  <sub><details><summary>1 image...</summary>![Before: translucent grey ColorFiltered box bleeds over white dialog](https://github.com/user-attachments/assets/55acc40d-da81-4d0a-810d-93f60e76389c) | ![After: white dialog renders cleanly above the ColorFiltered layer](https://github.com/user-attachments/assets/2e2bb579-1392-43e5-a245-88fa0abe7e24)</details></sub>

* **[Yann Vanneth](https://github.com/YannVanneth)** &mdash; Implement describeApproximatePaintClip in clipping render objects<br />
  <sub>[#196888](https://github.com/flutter/flutter/pull/196888) merged on December 7, 2026 &mdash; **Large:** [13 comments](https://github.com/flutter/flutter/pull/196888) over 2 weeks, 700 additions and 7 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [chunhtai](https://github.com/chunhtai), [Hannah Jin](https://github.com/hannah-hyj)</sub><br />

* **[chunhtai](https://github.com/chunhtai)** &mdash; Makes a11y evaluation public and refactor a11y guideline around it<br />
  <sub>[#196544](https://github.com/flutter/flutter/pull/196544) merged on December 10, 2026 &mdash; **Extra large:** [43 comments](https://github.com/flutter/flutter/pull/196544) over 3 weeks, 1496 additions and 642 deletions in 14 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Hannah Jin](https://github.com/hannah-hyj)</sub><br />

* **[Emir Gunumdogdu](https://github.com/gunumdogdu)** &mdash; Draw content inside an earlier platform view overlay instead of dropping it<br />
  <sub>[#197308](https://github.com/flutter/flutter/pull/197308) merged on December 10, 2026 &mdash; **Small:** [15 comments](https://github.com/flutter/flutter/pull/197308) over 2 weeks, 129 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [walley892](https://github.com/walley892), [Jim Graham](https://github.com/flar)</sub><br />
  <sub><details><summary>1 image...</summary><img src="https://raw.githubusercontent.com/gunumdogdu/flutter/pr-166682-assets/pr-assets/before_after_166682.png" width="560" alt="Before: the dialog shows only the platform view. After: the red bar and the text below it are drawn too."></details></sub>

* **[maitycyrus](https://github.com/maitycyrus)** &mdash; Add animationBehavior to ImplicitlyAnimatedWidget<br />
  <sub>[#194468](https://github.com/flutter/flutter/pull/194468) merged on December 8, 2026 &mdash; **Small:** [33 comments](https://github.com/flutter/flutter/pull/194468) over 1 month, 266 additions and 10 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Victor Sanni](https://github.com/victorsanni), [Hannah Jin](https://github.com/hannah-hyj)</sub><br />

* **[b-luk](https://github.com/b-luk)** &mdash; [Impeller] Limit outstanding presents in the Android hardware buffer swapchain<br />
  <sub>[#197804](https://github.com/flutter/flutter/pull/197804) merged on December 7, 2026 &mdash; **Small:** [15 comments](https://github.com/flutter/flutter/pull/197804) over 4 days, 183 additions and 64 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Fix sheet dismissal over platform views<br />
  <sub>[#198037](https://github.com/flutter/flutter/pull/198037) merged on December 10, 2026 &mdash; **Medium:** [12 comments](https://github.com/flutter/flutter/pull/198037) over 2 days, 331 additions and 11 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Joel Winarske](https://github.com/jwinarske)** &mdash; [Impeller] Trace the Vulkan submit and pass setup path<br />
  <sub>[#193400](https://github.com/flutter/flutter/pull/193400) merged on December 8, 2026 &mdash; **Small:** [24 comments](https://github.com/flutter/flutter/pull/193400) over 2 months, 11 additions and 0 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add polymorphic FlutterDevice seams to resident runners<br />
  <sub>[#197231](https://github.com/flutter/flutter/pull/197231) merged on December 8, 2026 &mdash; **Extra large:** [22 comments](https://github.com/flutter/flutter/pull/197231) over 2 weeks, 1776 additions and 343 deletions in 15 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Leapward-Koex](https://github.com/Leapward-Koex)** &mdash; [Windows] Stop idle Direct Manipulation timer polling<br />
  <sub>[#195880](https://github.com/flutter/flutter/pull/195880) merged on December 9, 2026 &mdash; **Medium:** [21 comments](https://github.com/flutter/flutter/pull/195880) over 1 month, 410 additions and 10 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matej Knopp](https://github.com/knopp), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Camille Simon](https://github.com/camsim99)** &mdash; [Android] Honor `Texture.freeze` on the SurfaceTexture backend<br />
  <sub>[#197634](https://github.com/flutter/flutter/pull/197634) merged on December 10, 2026 &mdash; **Medium:** [11 comments](https://github.com/flutter/flutter/pull/197634) over 1 week, 344 additions and 22 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jim Graham](https://github.com/flar)</sub><br />

* **[Joelle Mahfoud](https://github.com/joellemd)** &mdash; [Impeller] Wait for the GL blit before sampling SurfaceTexture on Vulkan<br />
  <sub>[#197802](https://github.com/flutter/flutter/pull/197802) merged on December 10, 2026 &mdash; **Large:** [13 comments](https://github.com/flutter/flutter/pull/197802) over 1 week, 744 additions and 92 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [John "codefu" McDole](https://github.com/jtmcdole), [Andy Wolff](https://github.com/andywolff), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; Add AT-SPI integration tests for Linux accessibility<br />
  <sub>[#196351](https://github.com/flutter/flutter/pull/196351) merged on December 10, 2026 &mdash; **Extra large:** [34 comments](https://github.com/flutter/flutter/pull/196351) over 4 weeks, 2091 additions and 0 deletions in 20 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Naman Goyal](https://github.com/NamanGoyalK)** &mdash; Gracefully handle ShaderCompilerException in writeBundle and copy_assets<br />
  <sub>[#194634](https://github.com/flutter/flutter/pull/194634) merged on December 7, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/flutter/pull/194634) over 1 month, 242 additions and 10 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[August](https://github.com/Gustl22)** &mdash; feat: Support local Windows arm64 engine build<br />
  <sub>[#191560](https://github.com/flutter/flutter/pull/191560) merged on December 7, 2026 &mdash; **Small:** [23 comments](https://github.com/flutter/flutter/pull/191560) over 3 months, 52 additions and 9 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Gray Mackall](https://github.com/gmackall)** &mdash; Track intent-based HCPP analytics in build apk and appbundle<br />
  <sub>[#197816](https://github.com/flutter/flutter/pull/197816) merged on December 8, 2026 &mdash; **Large:** [4 comments](https://github.com/flutter/flutter/pull/197816) over 5 days, 797 additions and 24 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Camille Simon](https://github.com/camsim99)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Unify drawImageNine center rect rounding across CanvasKit and Skwasm<br />
  <sub>[#198383](https://github.com/flutter/flutter/pull/198383) merged on December 11, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/198383) over 1 day, 277 additions and 16 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />
  <sub><details><summary>1 image...</summary>![Before CanvasKit](https://github.com/user-attachments/assets/3089b960-eabc-4a38-b64e-cf8487489434) | ![Before Skwasm](https://github.com/user-attachments/assets/be743031-0579-4df8-a34b-e53e5740cf68) | ![After CanvasKit and Skwasm](https://github.com/user-attachments/assets/89dece82-daeb-40f5-81c6-ec5cb8894c9f)</details></sub>

* **[Victoria Ashworth](https://github.com/vashworth)** &mdash; Calculate and store checksum for darwin framework zip artifacts<br />
  <sub>[#196319](https://github.com/flutter/flutter/pull/196319) merged on December 11, 2026 &mdash; **Large:** [14 comments](https://github.com/flutter/flutter/pull/196319) over 1 month, 562 additions and 27 deletions in 13 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Support config actions and prompts in tool extensions<br />
  <sub>[#197032](https://github.com/flutter/flutter/pull/197032) merged on December 12, 2026 &mdash; **Extra large:** [13 comments](https://github.com/flutter/flutter/pull/197032) over 3 weeks, 1592 additions and 62 deletions in 18 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Camille Simon](https://github.com/camsim99)** &mdash; [Android] Migrate deferred components to Play Feature Delivery<br />
  <sub>[#197794](https://github.com/flutter/flutter/pull/197794) merged on December 11, 2026 &mdash; **Large:** [8 comments](https://github.com/flutter/flutter/pull/197794) over 1 week, 739 additions and 285 deletions in 13 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Gray Mackall](https://github.com/gmackall)</sub><br />

* **[Kishan Rathore](https://github.com/rkishan516)** &mdash; fix: enable no_runtimetype_in_tostring for packages/flutter<br />
  <sub>[#193278](https://github.com/flutter/flutter/pull/193278) merged on December 9, 2026 &mdash; **Small:** [13 comments](https://github.com/flutter/flutter/pull/193278) over 2 months, 5 additions and 4 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LongCatIsLooong](https://github.com/LongCatIsLooong)</sub><br />

* **[Qun Cheng](https://github.com/QuncCccccc)** &mdash; Remove legacy gen_defaults tool<br />
  <sub>[#198195](https://github.com/flutter/flutter/pull/198195) merged on December 10, 2026 &mdash; **Extra large:** [8 comments](https://github.com/flutter/flutter/pull/198195) over 1 day, 0 additions and 9608 deletions in 113 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[Lau Ching Jun](https://github.com/chingjun)** &mdash; [flutter_tools] Parameterize FlutterCommand<C>, migrate runner and simple commands<br />
  <sub>[#198270](https://github.com/flutter/flutter/pull/198270) merged on December 11, 2026 &mdash; **Extra large:** [27 comments](https://github.com/flutter/flutter/pull/198270) over 1 day, 3906 additions and 2590 deletions in 123 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Mouad Debbar](https://github.com/mdebbar)** &mdash; [flutter_tools] Release `_suiteLock` and close iframe on web test timeout<br />
  <sub>[#196918](https://github.com/flutter/flutter/pull/196918) merged on December 7, 2026 &mdash; **Large:** [18 comments](https://github.com/flutter/flutter/pull/196918) over 2 weeks, 599 additions and 85 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Ramy Akin Saidi](https://github.com/RamyAkin)** &mdash; [macOS] Create xcfilelists during project setup<br />
  <sub>[#195692](https://github.com/flutter/flutter/pull/195692) merged on December 10, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/195692) over 1 month, 66 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Victoria Ashworth](https://github.com/vashworth), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Extract FlutterPlatformViewMutator<br />
  <sub>[#197862](https://github.com/flutter/flutter/pull/197862) merged on December 7, 2026 &mdash; **Large:** [20 comments](https://github.com/flutter/flutter/pull/197862) over 4 days, 322 additions and 223 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[gaaclarke](https://github.com/gaaclarke)** &mdash; Moves windows to ThinLTO<br />
  <sub>[#196811](https://github.com/flutter/flutter/pull/196811) merged on December 8, 2026 &mdash; **Small:** [33 comments](https://github.com/flutter/flutter/pull/196811) over 3 weeks, 86 additions and 28 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Pause cached animated NetworkImages when nothing is listening<br />
  <sub>[#197426](https://github.com/flutter/flutter/pull/197426) merged on December 8, 2026 &mdash; **Medium:** [12 comments](https://github.com/flutter/flutter/pull/197426) over 1 week, 331 additions and 9 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Justin McCandless](https://github.com/justinmc)** &mdash; Dart bump 2026 q4<br />
  <sub>[#196480](https://github.com/flutter/flutter/pull/196480) merged on December 9, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/196480) over 3 weeks, 137 additions and 137 deletions in 137 files</sub><br />
  <sub>Reviewed by: [Kate Lovett](https://github.com/Piinks), [Jackson Gardner](https://github.com/eyebrowsoffire)</sub><br />

* **[Bruno Corona](https://github.com/mbcorona)** &mdash; Fix route staying offstage when a hero transition never starts<br />
  <sub>[#196835](https://github.com/flutter/flutter/pull/196835) merged on December 12, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/196835) over 3 weeks, 29 additions and 1 deletion in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Renzo Olivares](https://github.com/Renzo-Olivares)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Sanitize isolate RPC payloads and apply extension audit follow-ups<br />
  <sub>[#198009](https://github.com/flutter/flutter/pull/198009) merged on December 11, 2026 &mdash; **Extra large:** [15 comments](https://github.com/flutter/flutter/pull/198009) over 5 days, 1039 additions and 500 deletions in 26 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Lau Ching Jun](https://github.com/chingjun)** &mdash; [flutter_tools] Migrate BuildCommand, AssembleCommand, and build subcommands to composable contexts<br />
  <sub>[#198427](https://github.com/flutter/flutter/pull/198427) merged on December 11, 2026 &mdash; **Extra large:** [20 comments](https://github.com/flutter/flutter/pull/198427) over 15 hours, 1117 additions and 1241 deletions in 37 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [Impeller] Compile shader bundles for a subset of backends<br />
  <sub>[#190641](https://github.com/flutter/flutter/pull/190641) merged on December 11, 2026 &mdash; **Medium:** [18 comments](https://github.com/flutter/flutter/pull/190641) over 4 months, 288 additions and 85 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [b-luk](https://github.com/b-luk)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add WebFlutterDevice and unit tests<br />
  <sub>[#197232](https://github.com/flutter/flutter/pull/197232) merged on December 10, 2026 &mdash; **Extra large:** [7 comments](https://github.com/flutter/flutter/pull/197232) over 2 weeks, 2436 additions and 0 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Tong Mu](https://github.com/dkwingsmt)** &mdash; Fix PointerPanZoomUpdateEvent.localPan and localPanDelta under transformations<br />
  <sub>[#197350](https://github.com/flutter/flutter/pull/197350) merged on December 11, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197350) over 2 weeks, 228 additions and 7 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Renzo Olivares](https://github.com/Renzo-Olivares)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Replace ResidentWebRunner with WebFlutterDevice<br />
  <sub>[#197233](https://github.com/flutter/flutter/pull/197233) merged on December 11, 2026 &mdash; **Extra large:** [7 comments](https://github.com/flutter/flutter/pull/197233) over 2 weeks, 731 additions and 4930 deletions in 27 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Expand ExtensionDebuggingOptions and support prebuilt app launch on extension devices<br />
  <sub>[#195924](https://github.com/flutter/flutter/pull/195924) merged on December 11, 2026 &mdash; **Extra large:** [10 comments](https://github.com/flutter/flutter/pull/195924) over 1 month, 1124 additions and 407 deletions in 13 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Handle Windows reparse errors and POSIX unsupported symlink errors<br />
  <sub>[#192998](https://github.com/flutter/flutter/pull/192998) merged on December 8, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/192998) over 2 months, 194 additions and 8 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[randomizedcoder](https://github.com/randomizedcoder)** &mdash; [engine] Check types in StandardMethodCodec error envelope decode<br />
  <sub>[#197813](https://github.com/flutter/flutter/pull/197813) merged on December 11, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/flutter/pull/197813) over 1 week, 88 additions and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [zxdan](https://github.com/zxdan-git)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Do not hang when file locking is unsupported by the filesystem<br />
  <sub>[#192821](https://github.com/flutter/flutter/pull/192821) merged on December 8, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/192821) over 2 months, 229 additions and 4 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Ronit Rameja](https://github.com/master-wayne7)** &mdash; [web] Read the viewport size before the device pixel ratio<br />
  <sub>[#196963](https://github.com/flutter/flutter/pull/196963) merged on December 9, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/196963) over 2 weeks, 117 additions and 26 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [Flutter GPU] Add narrow integer, normalized, half float, and packed vertex formats<br />
  <sub>[#198089](https://github.com/flutter/flutter/pull/198089) merged on December 10, 2026 &mdash; **Large:** [11 comments](https://github.com/flutter/flutter/pull/198089) over 2 days, 1375 additions and 83 deletions in 15 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[LouiseHsu](https://github.com/LouiseHsu)** &mdash; Add FlutterIOSPointerEvent and converters<br />
  <sub>[#198106](https://github.com/flutter/flutter/pull/198106) merged on December 10, 2026 &mdash; **Medium:** [14 comments](https://github.com/flutter/flutter/pull/198106) over 2 days, 397 additions and 0 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken)</sub><br />

* **[Lau Ching Jun](https://github.com/chingjun)** &mdash; [flutter_tools] Add composable *Provider interfaces, Android/Java Locators, ToolDependencies.from, and test context bases<br />
  <sub>[#198101](https://github.com/flutter/flutter/pull/198101) merged on December 9, 2026 &mdash; **Extra large:** [15 comments](https://github.com/flutter/flutter/pull/198101) over 1 day, 2316 additions and 295 deletions in 79 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Andy Wolff](https://github.com/andywolff)** &mdash; [Impeller] Release swapchain GPUProbe on fence completion<br />
  <sub>[#197024](https://github.com/flutter/flutter/pull/197024) merged on December 10, 2026 &mdash; **Medium:** [9 comments](https://github.com/flutter/flutter/pull/197024) over 2 weeks, 305 additions and 15 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Namespace extension settings and add getConfigurationValues<br />
  <sub>[#197249](https://github.com/flutter/flutter/pull/197249) merged on December 9, 2026 &mdash; **Extra large:** [9 comments](https://github.com/flutter/flutter/pull/197249) over 2 weeks, 1469 additions and 433 deletions in 21 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [Tool] Resolve user's flutter fork remote in flutter_cp.dart<br />
  <sub>[#196398](https://github.com/flutter/flutter/pull/196398) merged on December 7, 2026 &mdash; **Large:** [7 comments](https://github.com/flutter/flutter/pull/196398) over 3 weeks, 507 additions and 75 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Reid Baker](https://github.com/reidbaker)</sub><br />

* **[gaaclarke](https://github.com/gaaclarke)** &mdash; [impeller] applies "clear context between frames" workaround to all "PowerVR Rogue GE8*" devices using Android 10<br />
  <sub>[#198091](https://github.com/flutter/flutter/pull/198091) merged on December 9, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/198091) over 1 day, 191 additions and 30 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [walley892](https://github.com/walley892)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Share FragmentProgram and uniform staging across CanvasKit and Skwasm<br />
  <sub>[#197971](https://github.com/flutter/flutter/pull/197971) merged on December 9, 2026 &mdash; **Extra large:** [9 comments](https://github.com/flutter/flutter/pull/197971) over 4 days, 1380 additions and 1439 deletions in 23 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Migrate PlatformViewMutator to Swift<br />
  <sub>[#198182](https://github.com/flutter/flutter/pull/198182) merged on December 11, 2026 &mdash; **Large:** [3 comments](https://github.com/flutter/flutter/pull/198182) over 2 days, 282 additions and 335 deletions in 10 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Add PlatformViewMutator tests<br />
  <sub>[#198117](https://github.com/flutter/flutter/pull/198117) merged on December 8, 2026 &mdash; **Medium:** [7 comments](https://github.com/flutter/flutter/pull/198117) over 12 hours, 338 additions and 0 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Matej Knopp](https://github.com/knopp)** &mdash; Allow plugins to retrieve View from identifier.<br />
  <sub>[#197214](https://github.com/flutter/flutter/pull/197214) merged on December 11, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197214) over 2 weeks, 243 additions and 21 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae), [Robert Ancell](https://github.com/robert-ancell)</sub><br />

* **[Kate Lovett](https://github.com/Piinks)** &mdash; Bump goldctl<br />
  <sub>[#198384](https://github.com/flutter/flutter/pull/198384) merged on December 11, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/198384) over 3 hours, 115 additions and 115 deletions in 10 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; [flutter_tools] Error on web/ asset collisions; warn on web/assets/<br />
  <sub>[#197999](https://github.com/flutter/flutter/pull/197999) merged on December 7, 2026 &mdash; **Medium:** [4 comments](https://github.com/flutter/flutter/pull/197999) over 1 day, 378 additions and 14 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add screenshot support to DeviceService<br />
  <sub>[#197622](https://github.com/flutter/flutter/pull/197622) merged on December 9, 2026 &mdash; **Medium:** [5 comments](https://github.com/flutter/flutter/pull/197622) over 1 week, 416 additions and 4 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[danielleon-cmd](https://github.com/danielleon-cmd)** &mdash; [Impeller] Skip SurfaceContextVK::UpdateSurfaceSize when there is no swapchain<br />
  <sub>[#197713](https://github.com/flutter/flutter/pull/197713) merged on December 9, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/197713) over 1 week, 32 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff)</sub><br />

* **[Lau Ching Jun](https://github.com/chingjun)** &mdash; [flutter_tools] Rename TemplatePathProvider to TemplateLocator<br />
  <sub>[#198281](https://github.com/flutter/flutter/pull/198281) merged on December 10, 2026 &mdash; **Large:** [1 comment](https://github.com/flutter/flutter/pull/198281) over 18 hours, 304 additions and 310 deletions in 57 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [Impeller] Fix stale Vulkan render pass and framebuffer reuse<br />
  <sub>[#197571](https://github.com/flutter/flutter/pull/197571) merged on December 11, 2026 &mdash; **Large:** [8 comments](https://github.com/flutter/flutter/pull/197571) over 1 week, 696 additions and 119 deletions in 16 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [widget_preview] Fix default `Theme` brightness and non-finite `Size`<br />
  <sub>[#198239](https://github.com/flutter/flutter/pull/198239) merged on December 11, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/198239) over 2 days, 139 additions and 28 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jessy Yameogo](https://github.com/jyameo)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Reuse reachable host `--debug-url` in `attach`<br />
  <sub>[#198083](https://github.com/flutter/flutter/pull/198083) merged on December 9, 2026 &mdash; **Medium:** [4 comments](https://github.com/flutter/flutter/pull/198083) over 1 day, 336 additions and 6 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [Flutter GPU] Complete OpenGL ES submissions once the GPU is done<br />
  <sub>[#198322](https://github.com/flutter/flutter/pull/198322) merged on December 12, 2026 &mdash; **Medium:** [9 comments](https://github.com/flutter/flutter/pull/198322) over 1 day, 454 additions and 4 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [walley892](https://github.com/walley892)</sub><br />

* **[Joelle Mahfoud](https://github.com/joellemd)** &mdash; [Impeller] Round SurfaceTexture trampoline size to avoid reallocation<br />
  <sub>[#197801](https://github.com/flutter/flutter/pull/197801) merged on December 9, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/197801) over 6 days, 95 additions and 6 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [Camille Simon](https://github.com/camsim99)</sub><br />

* **[MSOB7Y](https://github.com/MSOB7YY)** &mdash; [flutter_tools] Surface backend build errors on Windows<br />
  <sub>[#194908](https://github.com/flutter/flutter/pull/194908) merged on December 7, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/194908) over 1 month, 85 additions and 6 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[LongCatIsLooong](https://github.com/LongCatIsLooong)** &mdash; Version-gate #195731 to iOS 27 and above<br />
  <sub>[#197653](https://github.com/flutter/flutter/pull/197653) merged on December 7, 2026 &mdash; **Large:** [9 comments](https://github.com/flutter/flutter/pull/197653) over 6 days, 344 additions and 166 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [chunhtai](https://github.com/chunhtai)</sub><br />

* **[ryoganaruse](https://github.com/ryoganaruse)** &mdash; [flutter_tools] Substitute ${VAR} build settings in Info.plist<br />
  <sub>[#196098](https://github.com/flutter/flutter/pull/196098) merged on December 11, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/196098) over 1 month, 80 additions and 2 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[John "codefu" McDole](https://github.com/jtmcdole)** &mdash; ci(brinup): Remove Linux windowing_test from bringup:true<br />
  <sub>[#198464](https://github.com/flutter/flutter/pull/198464) merged on December 11, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/198464) over 4 hours, 0 additions and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma), [Zachary Anderson](https://github.com/zanderso)</sub><br />

* **[Elliott Brooks](https://github.com/elliette)** &mdash; [docs][ecosystem] Document breaking changes workflow for batched-release packages<br />
  <sub>[#197807](https://github.com/flutter/flutter/pull/197807) merged on December 10, 2026 &mdash; **Small:** [13 comments](https://github.com/flutter/flutter/pull/197807) over 1 week, 14 additions and 2 deletions in 1 file</sub><br />
  <sub>Reviewed by: [Tong Mu](https://github.com/dkwingsmt), [Qun Cheng](https://github.com/QuncCccccc), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[Loïc Sharma](https://github.com/loic-sharma)** &mdash; Document Flutter's third-party forks<br />
  <sub>[#197884](https://github.com/flutter/flutter/pull/197884) merged on December 7, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/flutter/pull/197884) over 3 days, 109 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Tom Anderson](https://github.com/andogq)** &mdash; [linux] Update parent surface on top level `map-event`<br />
  <sub>[#197829](https://github.com/flutter/flutter/pull/197829) merged on December 9, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/197829) over 6 days, 213 additions and 1 deletion in 3 files</sub><br />
  <sub>Reviewed by: [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Teddy Yeung](https://github.com/TeddyYeung)** &mdash; [web] Decode images once in instantiateImageCodecWithSize<br />
  <sub>[#196029](https://github.com/flutter/flutter/pull/196029) merged on December 8, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/196029) over 1 month, 187 additions and 15 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Vukan-Levi9](https://github.com/Vukan-Levi9)** &mdash; [flutter_tools] Fix pubspec environment typo in mock test data<br />
  <sub>[#197381](https://github.com/flutter/flutter/pull/197381) merged on December 10, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197381) over 2 weeks, 2 additions and 2 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken), [Michael Goderbauer](https://github.com/goderbauer)</sub><br />

* **[LouiseHsu](https://github.com/LouiseHsu)** &mdash; Move engine spawn path into FlutterShell <br />
  <sub>[#198102](https://github.com/flutter/flutter/pull/198102) merged on December 9, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/flutter/pull/198102) over 1 day, 142 additions and 42 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken)</sub><br />

* **[Prasad  Navale](https://github.com/prasad2512)** &mdash; [Android] Register TIME_12_24 ContentObserver in FlutterView to send use24HourFormat on system changes<br />
  <sub>[#196576](https://github.com/flutter/flutter/pull/196576) merged on December 9, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/flutter/pull/196576) over 3 weeks, 111 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Reid Baker](https://github.com/reidbaker), [chunhtai](https://github.com/chunhtai)</sub><br />

* **[James O'Leary](https://github.com/jpohhhh)** &mdash; [web] Read ImageDescriptor.raw rowBytes as bytes<br />
  <sub>[#198166](https://github.com/flutter/flutter/pull/198166) merged on December 10, 2026 &mdash; **Small:** [16 comments](https://github.com/flutter/flutter/pull/198166) over 2 days, 87 additions and 11 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Rusino](https://github.com/Rusino)** &mdash; Reuse matching PaintIDs in ParagraphBuilderSkia::CreatePaintID<br />
  <sub>[#196137](https://github.com/flutter/flutter/pull/196137) merged on December 8, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/196137) over 1 month, 179 additions and 13 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [b-luk](https://github.com/b-luk)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; [web] Release Skwasm WebGL contexts on surface disposal<br />
  <sub>[#198011](https://github.com/flutter/flutter/pull/198011) merged on December 10, 2026 &mdash; **Small:** [16 comments](https://github.com/flutter/flutter/pull/198011) over 4 days, 278 additions and 4 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [engine] Mark AOT VM service isolate runnable<br />
  <sub>[#198076](https://github.com/flutter/flutter/pull/198076) merged on December 8, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/198076) over 23 hours, 105 additions and 8 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Diego López](https://github.com/diegolopezrm)** &mdash; [web] Stop placeElement() from dereferencing an element a blur already removed<br />
  <sub>[#194057](https://github.com/flutter/flutter/pull/194057) merged on December 11, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/flutter/pull/194057) over 2 months, 122 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen), [zhongliugo](https://github.com/flutter-zl)</sub><br />

* **[LongCatIsLooong](https://github.com/LongCatIsLooong)** &mdash; Add a Swift section to the engine CONTRIBUTING.md<br />
  <sub>[#197427](https://github.com/flutter/flutter/pull/197427) merged on December 8, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/flutter/pull/197427) over 1 week, 21 additions and 2 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Slava Egorov](https://github.com/mraleph)** &mdash; [flutter_tools] Roll package:native_stack_traces to 0.7.3<br />
  <sub>[#198312](https://github.com/flutter/flutter/pull/198312) merged on December 11, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/198312) over 1 day, 4 additions and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Daco Harkes](https://github.com/dcharkes)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Add an embedder API iOS simulator builder<br />
  <sub>[#198099](https://github.com/flutter/flutter/pull/198099) merged on December 8, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/198099) over 21 hours, 75 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jenn Magder](https://github.com/jmagman)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Add TouchInterceptingView workaround tests<br />
  <sub>[#198429](https://github.com/flutter/flutter/pull/198429) merged on December 12, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/198429) over 19 hours, 128 additions and 0 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Deduplicate Renderer.dumpDebugInfo across CanvasKit and Skwasm<br />
  <sub>[#198185](https://github.com/flutter/flutter/pull/198185) merged on December 10, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/198185) over 1 day, 99 additions and 42 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Gray Mackall](https://github.com/gmackall)** &mdash; [Android] Use View.setAlpha instead of LAYER_TYPE_HARDWARE in FlutterMutatorView<br />
  <sub>[#198253](https://github.com/flutter/flutter/pull/198253) merged on December 10, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/198253) over 7 hours, 187 additions and 10 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matt Boetger](https://github.com/mboetger)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Harden typeface and text-style disposal on exception paths<br />
  <sub>[#198382](https://github.com/flutter/flutter/pull/198382) merged on December 11, 2026 &mdash; **Medium:** [3 comments](https://github.com/flutter/flutter/pull/198382) over 1 day, 295 additions and 53 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Construct LayerSceneBuilder directly in ui.SceneBuilder<br />
  <sub>[#198184](https://github.com/flutter/flutter/pull/198184) merged on December 9, 2026 &mdash; **Small:** [0 comments](https://github.com/flutter/flutter/pull/198184) over 17 hours, 17 additions and 13 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Elliott Brooks](https://github.com/elliette)** &mdash; [ecosystem][docs] Describes use of `resolveStyleVariant` in the M3E migration instructions<br />
  <sub>[#198084](https://github.com/flutter/flutter/pull/198084) merged on December 8, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/198084) over 2 hours, 9 additions and 19 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Reject empty CkSurface sizes instead of demoting WebGL to software<br />
  <sub>[#198162](https://github.com/flutter/flutter/pull/198162) merged on December 9, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/198162) over 10 hours, 209 additions and 40 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Migrate first responder tests to Swift<br />
  <sub>[#198413](https://github.com/flutter/flutter/pull/198413) merged on December 11, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/198413) over 17 hours, 66 additions and 32 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Add ClippingMaskView tests<br />
  <sub>[#198416](https://github.com/flutter/flutter/pull/198416) merged on December 11, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/198416) over 16 hours, 108 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Rename FlutterPlatformViewMutator<br />
  <sub>[#198032](https://github.com/flutter/flutter/pull/198032) merged on December 7, 2026 &mdash; **Medium:** [5 comments](https://github.com/flutter/flutter/pull/198032) over 1 hour, 208 additions and 204 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Zachary Anderson](https://github.com/zanderso)** &mdash; Avoid allocating closure Context in GestureBinding.dispatchEvent hot path<br />
  <sub>[#197994](https://github.com/flutter/flutter/pull/197994) merged on December 10, 2026 &mdash; **Medium:** [2 comments](https://github.com/flutter/flutter/pull/197994) over 5 days, 269 additions and 38 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Renzo Olivares](https://github.com/Renzo-Olivares)</sub><br />

* **[Matej Knopp](https://github.com/knopp)** &mdash; Fix build with vulkan + impeller + shell_enable_gl=false<br />
  <sub>[#198373](https://github.com/flutter/flutter/pull/198373) merged on December 11, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/198373) over 5 hours, 7 additions and 56 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Wrap CkPicture.toImageSync JS throwables and harden snapshot cleanup<br />
  <sub>[#197967](https://github.com/flutter/flutter/pull/197967) merged on December 8, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/197967) over 3 days, 215 additions and 48 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Justin McCandless](https://github.com/justinmc)** &mdash; Add flutter/tests PRs to framework triage<br />
  <sub>[#198375](https://github.com/flutter/flutter/pull/198375) merged on December 10, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/198375) over 39 minutes, 1 addition and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Victor Sanni](https://github.com/victorsanni)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; macOS: Report an error for invalid creation params<br />
  <sub>[#198034](https://github.com/flutter/flutter/pull/198034) merged on December 7, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/198034) over 20 hours, 45 additions and 3 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Report an error for invalid creation params<br />
  <sub>[#198033](https://github.com/flutter/flutter/pull/198033) merged on December 7, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/198033) over 20 hours, 97 additions and 3 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Use a scheme for embedder API unit tests<br />
  <sub>[#198028](https://github.com/flutter/flutter/pull/198028) merged on December 7, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/198028) over 21 hours, 132 additions and 85 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Victoria Ashworth](https://github.com/vashworth)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Add PlatformViewsController channel tests<br />
  <sub>[#198412](https://github.com/flutter/flutter/pull/198412) merged on December 11, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/198412) over 17 hours, 151 additions and 0 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[John "codefu" McDole](https://github.com/jtmcdole)** &mdash; fix(testing): Pass PowerShell executable and arguments separately to Process.run<br />
  <sub>[#198495](https://github.com/flutter/flutter/pull/198495) merged on December 12, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/198495) over 4 hours, 21 additions and 16 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Alexander Aprelev](https://github.com/aam), [Loïc Sharma](https://github.com/loic-sharma)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Migrate CkContourMeasure to direct FrameArena disposal<br />
  <sub>[#198393](https://github.com/flutter/flutter/pull/198393) merged on December 11, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/198393) over 21 hours, 169 additions and 9 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS,macOS: Make Logger and withTrace public<br />
  <sub>[#197854](https://github.com/flutter/flutter/pull/197854) merged on December 7, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/197854) over 3 days, 32 additions and 8 deletions in 5 files</sub><br />
  <sub>Reviewed by: [LongCatIsLooong](https://github.com/LongCatIsLooong), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin), [Jenn Magder](https://github.com/jmagman)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [Linux] Remove the platform OpenGL context<br />
  <sub>[#198295](https://github.com/flutter/flutter/pull/198295) merged on December 10, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/198295) over 11 hours, 73 additions and 128 deletions in 10 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Matthew Kosarek](https://github.com/mattkae)** &mdash; linux: fix the subsurface renderer reading the engine after it has been released<br />
  <sub>[#198172](https://github.com/flutter/flutter/pull/198172) merged on December 9, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/198172) over 23 hours, 78 additions and 10 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Skip build hooks when no asset types are supported<br />
  <sub>[#198252](https://github.com/flutter/flutter/pull/198252) merged on December 9, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/198252) over 2 hours, 51 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Daco Harkes](https://github.com/dcharkes)</sub><br />

* **[Matthew Kosarek](https://github.com/mattkae)** &mdash; Windows revert d3d11 multithread mitigation<br />
  <sub>[#198054](https://github.com/flutter/flutter/pull/198054) merged on December 8, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/198054) over 1 day, 0 additions and 70 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Exclude root from `resolveWorkspacePattern`<br />
  <sub>[#198234](https://github.com/flutter/flutter/pull/198234) merged on December 11, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/198234) over 2 days, 87 additions and 2 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Konstantin Scheglov](https://github.com/scheglov)** &mdash; Remove pre-3.0 language version overrides in dev/<br />
  <sub>[#198426](https://github.com/flutter/flutter/pull/198426) merged on December 11, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/198426) over 14 hours, 6 additions and 19 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [chunhtai](https://github.com/chunhtai)</sub><br />

* **[chunhtai](https://github.com/chunhtai)** &mdash; Use package barrel imports instead of cross-layer relative imports<br />
  <sub>[#198179](https://github.com/flutter/flutter/pull/198179) merged on December 9, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/198179) over 18 hours, 8 additions and 13 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Justin McCandless](https://github.com/justinmc), [Hannah Jin](https://github.com/hannah-hyj)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [engine][embedder] Bundle VM service artifacts and document embedders<br />
  <sub>[#198287](https://github.com/flutter/flutter/pull/198287) merged on December 10, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/198287) over 16 hours, 49 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [tool][engine] Bundle `vmservice_snapshot.dill` and log missing kernel<br />
  <sub>[#198261](https://github.com/flutter/flutter/pull/198261) merged on December 10, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/198261) over 21 hours, 46 additions and 0 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [Linux] Keep the renderers' task runner until finalized<br />
  <sub>[#198307](https://github.com/flutter/flutter/pull/198307) merged on December 10, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/198307) over 15 hours, 39 additions and 13 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [Linux] Handle the view being destroyed while waiting to draw<br />
  <sub>[#198304](https://github.com/flutter/flutter/pull/198304) merged on December 10, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/198304) over 9 hours, 91 additions and 3 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae), [Tom Anderson](https://github.com/andogq)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Drop dead `UnsupportedError` arm in `ExtensionEmulators`<br />
  <sub>[#197879](https://github.com/flutter/flutter/pull/197879) merged on December 7, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197879) over 4 days, 0 additions and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Victoria Ashworth](https://github.com/vashworth)** &mdash; Redistribute iOS/macOS test owners<br />
  <sub>[#198374](https://github.com/flutter/flutter/pull/198374) merged on December 10, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/198374) over 47 minutes, 23 additions and 23 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Qun Cheng](https://github.com/QuncCccccc)** &mdash; Note removal of legacy gen_defaults script in Material generated comments<br />
  <sub>[#198381](https://github.com/flutter/flutter/pull/198381) merged on December 11, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/198381) over 1 day, 106 additions and 0 deletions in 45 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[Rusino](https://github.com/Rusino)** &mdash; Make text position expectations tolerant to sub-pixel glyph advance changes<br />
  <sub>[#198006](https://github.com/flutter/flutter/pull/198006) merged on December 8, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/198006) over 2 days, 70 additions and 38 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Renzo Olivares](https://github.com/Renzo-Olivares), [Victor Sanni](https://github.com/victorsanni)</sub><br />

* **[Matthew Kosarek](https://github.com/mattkae)** &mdash; [Windows] Roll ANGLE fork to fix EGL/GL thread race<br />
  <sub>[#198072](https://github.com/flutter/flutter/pull/198072) merged on December 8, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/198072) over 19 hours, 7 additions and 1 deletion in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Mouad Debbar](https://github.com/mdebbar)** &mdash; Fix the Buildbucket build ID sent to Skia Gold in presubmit<br />
  <sub>[#198504](https://github.com/flutter/flutter/pull/198504) merged on December 13, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/198504) over 1 day, 178 additions and 2 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken)</sub><br />

* **[Trevor Davis](https://github.com/T-Davis)** &mdash; [web] Listen for IME composition in the semantics text editing strategy<br />
  <sub>[#197888](https://github.com/flutter/flutter/pull/197888) merged on December 11, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197888) over 1 week, 97 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Mouad Debbar](https://github.com/mdebbar)** &mdash; [web] Apply 16px iOS minimum font size to default text editing inputs<br />
  <sub>[#198272](https://github.com/flutter/flutter/pull/198272) merged on December 12, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/198272) over 2 days, 212 additions and 37 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [Linux] Keep the view renderer until the view is finalized<br />
  <sub>[#198302](https://github.com/flutter/flutter/pull/198302) merged on December 10, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/198302) over 14 hours, 40 additions and 3 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Tom Anderson](https://github.com/andogq)</sub><br />

* **[Morgan :)](https://github.com/davidmorgan)** &mdash; [vitool] Take a URI for --part-of<br />
  <sub>[#197927](https://github.com/flutter/flutter/pull/197927) merged on December 7, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/197927) over 3 days, 6 additions and 4 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Michael Goderbauer](https://github.com/goderbauer)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [Tool] Run `flutter_tools` subpackage tests in `tool_tests_general`<br />
  <sub>[#198191](https://github.com/flutter/flutter/pull/198191) merged on December 11, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/198191) over 2 days, 24 additions and 2 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [Tool] Run `flutter_tools` subpackage tests in `tool_tests_general`<br />
  <sub>[#198007](https://github.com/flutter/flutter/pull/198007) merged on December 7, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/198007) over 1 day, 24 additions and 2 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Roll `dwds`, `dds`, `devtools_shared`, and `sse`<br />
  <sub>[#198472](https://github.com/flutter/flutter/pull/198472) merged on December 11, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/198472) over 3 hours, 13 additions and 13 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Konstantin Scheglov](https://github.com/scheglov)** &mdash; Use map literals instead of .new() in test bindings<br />
  <sub>[#197922](https://github.com/flutter/flutter/pull/197922) merged on December 7, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/197922) over 3 days, 3 additions and 3 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [chunhtai](https://github.com/chunhtai)</sub><br />

* **[Reid-Agent](https://github.com/reidbaker-agent)** &mdash; Update skills_lint to 0.5.4<br />
  <sub>[#198063](https://github.com/flutter/flutter/pull/198063) merged on December 7, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/198063) over 2 hours, 4 additions and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Reid Baker](https://github.com/reidbaker), [John "codefu" McDole](https://github.com/jtmcdole)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [Engine] Remove legacy `vmservice_io` sources from `sky_engine`<br />
  <sub>[#197757](https://github.com/flutter/flutter/pull/197757) merged on December 7, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197757) over 5 days, 1 addition and 7 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [Flutter GPU] Fix buffer range handling in DeviceBuffer, HostBuffer and RenderPass<br />
  <sub>[#198120](https://github.com/flutter/flutter/pull/198120) merged on December 8, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/198120) over 14 hours, 155 additions and 22 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jochum van der Ploeg](https://github.com/wolfenrain)</sub><br />

* **[Andy Wolff](https://github.com/andywolff)** &mdash; android_hardware_smoke_test: Pin font and color space<br />
  <sub>[#197950](https://github.com/flutter/flutter/pull/197950) merged on December 7, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197950) over 3 days, 32 additions and 1 deletion in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [b-luk](https://github.com/b-luk)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Trigger hot restart on rejected widget preview reloads<br />
  <sub>[#198254](https://github.com/flutter/flutter/pull/198254) merged on December 10, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/198254) over 23 hours, 110 additions and 7 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jessy Yameogo](https://github.com/jyameo)</sub><br />

* **[Mohammed Al-Samarraie](https://github.com/mohamedalsamrai)** &mdash; Fix slot allocation and hot reload for FragmentShader uniform arrays<br />
  <sub>[#198445](https://github.com/flutter/flutter/pull/198445) merged on December 11, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/198445) over 12 hours, 14 additions and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [walley892](https://github.com/walley892), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Remove bringup from embedder API builder<br />
  <sub>[#198206](https://github.com/flutter/flutter/pull/198206) merged on December 9, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/198206) over 11 hours, 0 additions and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [John "codefu" McDole](https://github.com/jtmcdole)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Update overlay contents scale every frame<br />
  <sub>[#197827](https://github.com/flutter/flutter/pull/197827) merged on December 7, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197827) over 4 days, 51 additions and 5 deletions in 4 files</sub><br />
  <sub>Reviewed by: [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[randomizedcoder](https://github.com/randomizedcoder)** &mdash; [Linux] keyboard layout 64bit<br />
  <sub>[#198199](https://github.com/flutter/flutter/pull/198199) merged on December 11, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/198199) over 2 days, 56 additions and 2 deletions in 2 files</sub><br />
  <sub>Reviewed by: [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Lau Ching Jun](https://github.com/chingjun)** &mdash; [flutter_tools] Extract TargetDevicesCommandMixin from FlutterCommand<br />
  <sub>[#197848](https://github.com/flutter/flutter/pull/197848) merged on December 7, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197848) over 4 days, 135 additions and 68 deletions in 9 files</sub><br />
  <sub>Reviewed by: [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[flutteractionsbot](https://github.com/flutteractionsbot)** &mdash; Sync CHANGELOG.md from stable<br />
  <sub>[#198389](https://github.com/flutter/flutter/pull/198389) merged on December 11, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/198389) over 8 hours, 12 additions and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LongCatIsLooong](https://github.com/LongCatIsLooong)</sub><br />

* **[Lau Ching Jun](https://github.com/chingjun)** &mdash; Reland "[flutter_tools] Add composable *Provider interfaces, Android/Java Locators, ToolDependencies.from, and test context bases"<br />
  <sub>[#198290](https://github.com/flutter/flutter/pull/198290) merged on December 10, 2026 &mdash; **Extra large:** [3 comments](https://github.com/flutter/flutter/pull/198290) over 2 hours, 2317 additions and 296 deletions in 80 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; Reland "[flutter_tools] Add screenshot support to DeviceService"<br />
  <sub>[#198228](https://github.com/flutter/flutter/pull/198228) merged on December 9, 2026 &mdash; **Medium:** [1 comment](https://github.com/flutter/flutter/pull/198228) over 3 hours, 415 additions and 4 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; Reland "[flutter_tools] Remove legacy widget preview detection"<br />
  <sub>[#197710](https://github.com/flutter/flutter/pull/197710) merged on December 8, 2026 &mdash; **Extra large:** [3 comments](https://github.com/flutter/flutter/pull/197710) over 1 week, 649 additions and 4443 deletions in 35 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Sam Rawlins](https://github.com/srawlins)</sub><br />

### November 28, 2026 to December 4, 2026

<details>
<summary>136 commits...</summary>

* **[Tom Anderson](https://github.com/andogq)** &mdash; [linux] Fix Wayland subsurface scaling<br />
  <sub>[#197763](https://github.com/flutter/flutter/pull/197763) merged on December 3, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/197763) over 1 day, 246 additions and 2 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />
  <sub><details><summary>2 images...</summary><img width="1332" height="809" alt="image" src="https://github.com/user-attachments/assets/f2245351-2b4a-4193-910c-06c44ea3d4c4" /><img width="1332" height="809" alt="image" src="https://github.com/user-attachments/assets/b5e8880e-0487-4c4a-9bfb-65c57fc4375f" /></details></sub>

* **[YeungKC](https://github.com/YeungKC)** &mdash; [Linux] Enable semantics only when an assistive technology uses them<br />
  <sub>[#196281](https://github.com/flutter/flutter/pull/196281) merged on December 3, 2026 &mdash; **Large:** [28 comments](https://github.com/flutter/flutter/pull/196281) over 3 weeks, 695 additions and 4 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; [web] Switch CkOffscreenSurface to transferToImageBitmap<br />
  <sub>[#197022](https://github.com/flutter/flutter/pull/197022) merged on December 5, 2026 &mdash; **Large:** [27 comments](https://github.com/flutter/flutter/pull/197022) over 2 weeks, 605 additions and 21 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Pavel Akhrameev](https://github.com/Akhrameev)** &mdash; [ios] Fix safe area padding not updating when SystemUiMode changes on iOS 26.0 and iOS 26.0.1<br />
  <sub>[#186028](https://github.com/flutter/flutter/pull/186028) merged on December 1, 2026 &mdash; **Medium:** [82 comments](https://github.com/flutter/flutter/pull/186028) over 7 months, 381 additions and 1 deletion in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken), [LouiseHsu](https://github.com/LouiseHsu), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; Emit canonical URLs for API docs and defer cookie banner JS<br />
  <sub>[#196717](https://github.com/flutter/flutter/pull/196717) merged on December 1, 2026 &mdash; **Medium:** [14 comments](https://github.com/flutter/flutter/pull/196717) over 2 weeks, 371 additions and 1 deletion in 3 files</sub><br />
  <sub>Reviewed by: [Zachary Anderson](https://github.com/zanderso), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [John "codefu" McDole](https://github.com/jtmcdole)</sub><br />

* **[Sai kamal](https://github.com/Dantusaikamal)** &mdash; Exclude OverlayPortal children from Overlay baselines<br />
  <sub>[#193673](https://github.com/flutter/flutter/pull/193673) merged on December 2, 2026 &mdash; **Small:** [111 comments](https://github.com/flutter/flutter/pull/193673) over 2 months, 144 additions and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LongCatIsLooong](https://github.com/LongCatIsLooong), [Victor Sanni](https://github.com/victorsanni)</sub><br />

* **[Bui Dai Duong](https://github.com/definev)** &mdash; fix: Avoid retrying deferred semantics geometry on every flush<br />
  <sub>[#195590](https://github.com/flutter/flutter/pull/195590) merged on December 5, 2026 &mdash; **Small:** [24 comments](https://github.com/flutter/flutter/pull/195590) over 1 month, 143 additions and 26 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [chunhtai](https://github.com/chunhtai), [Hannah Jin](https://github.com/hannah-hyj)</sub><br />

* **[YeungKC](https://github.com/YeungKC)** &mdash; Fix AnimatedSize assertion with a zero duration<br />
  <sub>[#194781](https://github.com/flutter/flutter/pull/194781) merged on December 2, 2026 &mdash; **Medium:** [31 comments](https://github.com/flutter/flutter/pull/194781) over 1 month, 385 additions and 9 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Tong Mu](https://github.com/dkwingsmt), [Victor Sanni](https://github.com/victorsanni)</sub><br />

* **[gaaclarke](https://github.com/gaaclarke)** &mdash; Makes glyph atlas resize more robust to failures<br />
  <sub>[#197416](https://github.com/flutter/flutter/pull/197416) merged on December 1, 2026 &mdash; **Medium:** [14 comments](https://github.com/flutter/flutter/pull/197416) over 5 days, 334 additions and 96 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [b-luk](https://github.com/b-luk)</sub><br />

* **[Huy Ly](https://github.com/huylyvn)** &mdash; [Linux] Send touchpad pinch position to the scrolling manager<br />
  <sub>[#193659](https://github.com/flutter/flutter/pull/193659) merged on December 3, 2026 &mdash; **Medium:** [19 comments](https://github.com/flutter/flutter/pull/193659) over 2 months, 267 additions and 119 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Ignore AppleDouble test sidecars and reject non-UTF-8 test files<br />
  <sub>[#196133](https://github.com/flutter/flutter/pull/196133) merged on December 3, 2026 &mdash; **Medium:** [3 comments](https://github.com/flutter/flutter/pull/196133) over 3 weeks, 474 additions and 9 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [Impeller] Expand the vertex attribute formats and gate them by backend capability<br />
  <sub>[#190642](https://github.com/flutter/flutter/pull/190642) merged on November 30, 2026 &mdash; **Large:** [23 comments](https://github.com/flutter/flutter/pull/190642) over 3 months, 994 additions and 79 deletions in 22 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [walley892](https://github.com/walley892)</sub><br />

* **[YeungKC](https://github.com/YeungKC)** &mdash; Do not rebuild Image when TickerMode changes<br />
  <sub>[#194580](https://github.com/flutter/flutter/pull/194580) merged on December 4, 2026 &mdash; **Small:** [32 comments](https://github.com/flutter/flutter/pull/194580) over 1 month, 284 additions and 6 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Tong Mu](https://github.com/dkwingsmt), [chunhtai](https://github.com/chunhtai)</sub><br />

* **[Burak Karahan](https://github.com/MarlonJD)** &mdash; [web] Commit platform-view DOM after rasterization<br />
  <sub>[#195104](https://github.com/flutter/flutter/pull/195104) merged on December 4, 2026 &mdash; **Large:** [35 comments](https://github.com/flutter/flutter/pull/195104) over 1 month, 825 additions and 257 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Mouad Debbar](https://github.com/mdebbar)** &mdash; [skia_gold_client] Time out and retry stalled goldctl commands<br />
  <sub>[#196353](https://github.com/flutter/flutter/pull/196353) merged on December 4, 2026 &mdash; **Large:** [21 comments](https://github.com/flutter/flutter/pull/196353) over 3 weeks, 701 additions and 5 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Fall back to byte copy in ErrorHandlingFile.copy when File.copy fails<br />
  <sub>[#195910](https://github.com/flutter/flutter/pull/195910) merged on December 1, 2026 &mdash; **Medium:** [4 comments](https://github.com/flutter/flutter/pull/195910) over 3 weeks, 355 additions and 17 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Rusino](https://github.com/Rusino)** &mdash; [material_ui] Check the DropdownMenu label wrap contract instead of a fixed height<br />
  <sub>[#196539](https://github.com/flutter/flutter/pull/196539) merged on December 2, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/196539) over 2 weeks, 39 additions and 6 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Justin McCandless](https://github.com/justinmc)</sub><br />
  <sub><details><summary>2 images...</summary><img src="https://raw.githubusercontent.com/Rusino/flutter/193889ff2c70867ab2d0d856658a8a61e3367266/dropdown_wrap_before.png" width="400"><img src="https://raw.githubusercontent.com/Rusino/flutter/193889ff2c70867ab2d0d856658a8a61e3367266/dropdown_wrap_after.png" width="400"></details></sub>

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Remove standalone project template support from tool extensions prototype<br />
  <sub>[#195602](https://github.com/flutter/flutter/pull/195602) merged on December 5, 2026 &mdash; **Extra large:** [33 comments](https://github.com/flutter/flutter/pull/195602) over 1 month, 1189 additions and 1120 deletions in 22 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Filter out intermediate flavor dimensions in Gradle error handler<br />
  <sub>[#194498](https://github.com/flutter/flutter/pull/194498) merged on December 1, 2026 &mdash; **Small:** [12 comments](https://github.com/flutter/flutter/pull/194498) over 1 month, 79 additions and 8 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Reid Baker](https://github.com/reidbaker)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Use variable Roboto font for default CDN fallback and web_ui tests<br />
  <sub>[#197890](https://github.com/flutter/flutter/pull/197890) merged on December 4, 2026 &mdash; **Medium:** [8 comments](https://github.com/flutter/flutter/pull/197890) over 23 hours, 290 additions and 17 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />
  <sub><details><summary>2 images...</summary>![Before Baseline](https://github.com/user-attachments/assets/2a9942b2-80ba-4dbb-81b1-c77f10971b4a) | ![Before Emphasized](https://github.com/user-attachments/assets/d248c7fd-6775-4bd3-8f9f-cf2266b445f7)![After Baseline](https://github.com/user-attachments/assets/c41bd55c-8310-41d5-a0da-015bcf30a774) | ![After Emphasized](https://github.com/user-attachments/assets/935c94a9-cec2-4816-b986-73e2b6e5f833)</details></sub>

* **[Mouad Debbar](https://github.com/mdebbar)** &mdash; [web] Add `WebParagraph` and `SkParagraph` macrobenchmarks<br />
  <sub>[#195815](https://github.com/flutter/flutter/pull/195815) merged on November 30, 2026 &mdash; **Large:** [12 comments](https://github.com/flutter/flutter/pull/195815) over 3 weeks, 927 additions and 23 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Rusino](https://github.com/Rusino)</sub><br />

* **[LouiseHsu](https://github.com/LouiseHsu)** &mdash; Change default cache extent<br />
  <sub>[#195722](https://github.com/flutter/flutter/pull/195722) merged on November 30, 2026 &mdash; **Large:** [13 comments](https://github.com/flutter/flutter/pull/195722) over 1 month, 683 additions and 257 deletions in 31 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [chunhtai](https://github.com/chunhtai), [Hannah Jin](https://github.com/hannah-hyj)</sub><br />

* **[Chandra ObulaReddy](https://github.com/ChandraChaan)** &mdash; Include misspelledSelectionColor in SpellCheckConfiguration equality<br />
  <sub>[#195404](https://github.com/flutter/flutter/pull/195404) merged on December 1, 2026 &mdash; **Small:** [15 comments](https://github.com/flutter/flutter/pull/195404) over 1 month, 51 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [chunhtai](https://github.com/chunhtai), [Mairramer](https://github.com/Mairramer)</sub><br />

* **[Lucas SAUDON](https://github.com/lsaudon)** &mdash; [Impeller] Replay parent clips when restoring an advanced blend save layer without framebuffer fetch<br />
  <sub>[#197042](https://github.com/flutter/flutter/pull/197042) merged on December 2, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/197042) over 1 week, 57 additions and 2 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [b-luk](https://github.com/b-luk)</sub><br />
  <sub><details><summary>2 images...</summary><img width="200" alt="Before: the soft light layer renders as a square" src="https://raw.githubusercontent.com/lsaudon/flutter/pr-assets-160589/before.png" /><img width="200" alt="After: the soft light layer is clipped to the circle" src="https://raw.githubusercontent.com/lsaudon/flutter/pr-assets-160589/after.png" /></details></sub>

* **[Vinit Tailor](https://github.com/vinittailor)** &mdash; [flutter_tools] Ignore pubspec.yaml changes in nested directories not part of the project or workspace<br />
  <sub>[#197104](https://github.com/flutter/flutter/pull/197104) merged on December 4, 2026 &mdash; **Small:** [24 comments](https://github.com/flutter/flutter/pull/197104) over 1 week, 283 additions and 14 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Mouad Debbar](https://github.com/mdebbar)** &mdash; [web] Validate request paths and hosts in web test servers<br />
  <sub>[#197712](https://github.com/flutter/flutter/pull/197712) merged on December 4, 2026 &mdash; **Extra large:** [28 comments](https://github.com/flutter/flutter/pull/197712) over 3 days, 1347 additions and 343 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [Flutter GPU] Record pipeline state as plain data and cache pipelines per state<br />
  <sub>[#197190](https://github.com/flutter/flutter/pull/197190) merged on December 2, 2026 &mdash; **Large:** [24 comments](https://github.com/flutter/flutter/pull/197190) over 1 week, 516 additions and 185 deletions in 13 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Elijah Okoroh](https://github.com/okorohelijah)** &mdash; Pass --macho-sdk-version to gen_snapshot so App.framework reports the real SDK version<br />
  <sub>[#193526](https://github.com/flutter/flutter/pull/193526) merged on December 3, 2026 &mdash; **Medium:** [14 comments](https://github.com/flutter/flutter/pull/193526) over 2 months, 270 additions and 40 deletions in 16 files</sub><br />
  <sub>Reviewed by: [Ben Konyi](https://github.com/bkonyi), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Victoria Ashworth](https://github.com/vashworth)</sub><br />

* **[VeeraBabu Jakkula ](https://github.com/JakkulaVeerababu)** &mdash; [flutter_tools] Fail the compile instead of hanging when TestCompiler throws<br />
  <sub>[#195715](https://github.com/flutter/flutter/pull/195715) merged on December 5, 2026 &mdash; **Small:** [16 comments](https://github.com/flutter/flutter/pull/195715) over 1 month, 206 additions and 81 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add dark theme and ThemeMode.system to counter template<br />
  <sub>[#196389](https://github.com/flutter/flutter/pull/196389) merged on December 5, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/flutter/pull/196389) over 3 weeks, 49 additions and 21 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Justin McCandless](https://github.com/justinmc), [Mohellebi Abdessalem](https://github.com/AbdeMohlbi)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Unify ui.PictureRecorder and ui.Picture across CanvasKit and Skwasm<br />
  <sub>[#197352](https://github.com/flutter/flutter/pull/197352) merged on December 2, 2026 &mdash; **Extra large:** [12 comments](https://github.com/flutter/flutter/pull/197352) over 1 week, 1533 additions and 858 deletions in 38 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[gaaclarke](https://github.com/gaaclarke)** &mdash; [Impeller] Retain the source buffer of deferred GLES texture uploads<br />
  <sub>[#197275](https://github.com/flutter/flutter/pull/197275) merged on December 2, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197275) over 1 week, 77 additions and 1 deletion in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Harden CkSurface failure disposal and size it from its canvas<br />
  <sub>[#197064](https://github.com/flutter/flutter/pull/197064) merged on December 3, 2026 &mdash; **Large:** [15 comments](https://github.com/flutter/flutter/pull/197064) over 1 week, 531 additions and 57 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Mason Liu](https://github.com/masonliiu)** &mdash; [Linux] Fix stuck modifier when two keys are pressed as the same modifier<br />
  <sub>[#195565](https://github.com/flutter/flutter/pull/195565) merged on December 3, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/195565) over 1 month, 190 additions and 22 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Andy Wolff](https://github.com/andywolff)** &mdash; Guard SharedObjectVKT and clear TextureSourceVK frame_data_ before device teardown<br />
  <sub>[#196902](https://github.com/flutter/flutter/pull/196902) merged on December 5, 2026 &mdash; **Medium:** [8 comments](https://github.com/flutter/flutter/pull/196902) over 2 weeks, 289 additions and 19 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[victogomez-cs](https://github.com/victogomez-cs)** &mdash; Use the basic cursor when hovering a scrollbar<br />
  <sub>[#196469](https://github.com/flutter/flutter/pull/196469) merged on December 4, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/flutter/pull/196469) over 3 weeks, 265 additions and 11 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Tong Mu](https://github.com/dkwingsmt)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [tonic] Resume pause-on-start and pause-on-exit after interrupts<br />
  <sub>[#196831](https://github.com/flutter/flutter/pull/196831) merged on December 4, 2026 &mdash; **Medium:** [9 comments](https://github.com/flutter/flutter/pull/196831) over 2 weeks, 447 additions and 25 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[NemesisDev](https://github.com/NemesisDevX)** &mdash; [web][a11y] Reset scroll offsets when a list stops scrolling<br />
  <sub>[#195578](https://github.com/flutter/flutter/pull/195578) merged on November 30, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/195578) over 1 month, 187 additions and 5 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Hannah Jin](https://github.com/hannah-hyj), [zhongliugo](https://github.com/flutter-zl)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Retry and handle ERROR_DIR_NOT_EMPTY on Windows<br />
  <sub>[#193620](https://github.com/flutter/flutter/pull/193620) merged on December 2, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/193620) over 2 months, 118 additions and 48 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add WebContext, Device.createFlutterDevice, and WebDeviceLogReader<br />
  <sub>[#197230](https://github.com/flutter/flutter/pull/197230) merged on December 4, 2026 &mdash; **Large:** [12 comments](https://github.com/flutter/flutter/pull/197230) over 1 week, 1157 additions and 271 deletions in 25 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Reid-Agent](https://github.com/reidbaker-agent)** &mdash; [flutter_tools] Parse the Gradle version from the distribution file name<br />
  <sub>[#197715](https://github.com/flutter/flutter/pull/197715) merged on December 4, 2026 &mdash; **Small:** [15 comments](https://github.com/flutter/flutter/pull/197715) over 3 days, 162 additions and 7 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Reid Baker](https://github.com/reidbaker), [Gray Mackall](https://github.com/gmackall)</sub><br />

* **[Eduardo de Souza Alves](https://github.com/EduardoSA8006)** &mdash; [engine] Throw instead of crashing when loadFontFromList is called off the root isolate<br />
  <sub>[#197336](https://github.com/flutter/flutter/pull/197336) merged on December 5, 2026 &mdash; **Small:** [14 comments](https://github.com/flutter/flutter/pull/197336) over 1 week, 23 additions and 1 deletion in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [zxdan](https://github.com/zxdan-git)</sub><br />

* **[LouiseHsu](https://github.com/LouiseHsu)** &mdash; Move Shell ownership into FlutterShell<br />
  <sub>[#197745](https://github.com/flutter/flutter/pull/197745) merged on December 3, 2026 &mdash; **Large:** [18 comments](https://github.com/flutter/flutter/pull/197745) over 1 day, 418 additions and 127 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Dynamically derive flutter SDK bounds for package and plugin templates<br />
  <sub>[#194505](https://github.com/flutter/flutter/pull/194505) merged on December 1, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/194505) over 1 month, 68 additions and 14 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ortes](https://github.com/Ortes)** &mdash; [web] Keep focus when a semantics node is inserted above a text field<br />
  <sub>[#196240](https://github.com/flutter/flutter/pull/196240) merged on December 4, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/flutter/pull/196240) over 3 weeks, 128 additions and 6 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Hannah Jin](https://github.com/hannah-hyj), [zhongliugo](https://github.com/flutter-zl)</sub><br />

* **[Matt Boetger](https://github.com/mboetger)** &mdash; [Android] Release JNI local references in PlatformViewAndroidJNIImpl<br />
  <sub>[#196397](https://github.com/flutter/flutter/pull/196397) merged on December 3, 2026 &mdash; **Large:** [6 comments](https://github.com/flutter/flutter/pull/196397) over 3 weeks, 578 additions and 86 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Reid Baker](https://github.com/reidbaker)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add emulator discovery, launch, and creation support to DeviceService<br />
  <sub>[#194962](https://github.com/flutter/flutter/pull/194962) merged on December 3, 2026 &mdash; **Extra large:** [7 comments](https://github.com/flutter/flutter/pull/194962) over 1 month, 2184 additions and 125 deletions in 22 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add app resolution and installation support to DeviceService<br />
  <sub>[#194963](https://github.com/flutter/flutter/pull/194963) merged on December 5, 2026 &mdash; **Extra large:** [8 comments](https://github.com/flutter/flutter/pull/194963) over 1 month, 2481 additions and 58 deletions in 22 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Handle Windows ERROR_DIRECTORY (errno 267) in error_handling_io<br />
  <sub>[#192997](https://github.com/flutter/flutter/pull/192997) merged on December 3, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/192997) over 2 months, 222 additions and 3 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Remove legacy widget preview detection<br />
  <sub>[#192330](https://github.com/flutter/flutter/pull/192330) merged on November 30, 2026 &mdash; **Extra large:** [5 comments](https://github.com/flutter/flutter/pull/192330) over 2 months, 658 additions and 4431 deletions in 36 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Sam Rawlins](https://github.com/srawlins)</sub><br />

* **[gaaclarke](https://github.com/gaaclarke)** &mdash; Fix large glyphs from getting added to the glyph atlas in the FirstPassDispatcher<br />
  <sub>[#197405](https://github.com/flutter/flutter/pull/197405) merged on December 3, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197405) over 1 week, 139 additions and 11 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; flutter_tools: Don't suggest installing Rosetta<br />
  <sub>[#197699](https://github.com/flutter/flutter/pull/197699) merged on December 1, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197699) over 11 hours, 12 additions and 26 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jenn Magder](https://github.com/jmagman), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[gaaclarke](https://github.com/gaaclarke)** &mdash; [impeller] synchronize vulkan queues and the idle waiter<br />
  <sub>[#197793](https://github.com/flutter/flutter/pull/197793) merged on December 2, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/197793) over 5 hours, 235 additions and 31 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [walley892](https://github.com/walley892)</sub><br />

* **[tbodt](https://github.com/tbodt)** &mdash; Roll IANA language subtag registry to 2026-11-18<br />
  <sub>[#197556](https://github.com/flutter/flutter/pull/197556) merged on December 1, 2026 &mdash; **Extra large:** [7 comments](https://github.com/flutter/flutter/pull/197556) over 2 days, 2938 additions and 72 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Don't hold UIViews in OverlayLayerPool<br />
  <sub>[#197581](https://github.com/flutter/flutter/pull/197581) merged on November 30, 2026 &mdash; **Large:** [7 comments](https://github.com/flutter/flutter/pull/197581) over 15 hours, 429 additions and 247 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[gaaclarke](https://github.com/gaaclarke)** &mdash; Moves the vulkan barrier to api 31 and blocks bad mediatek devices.<br />
  <sub>[#197327](https://github.com/flutter/flutter/pull/197327) merged on December 1, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/197327) over 6 days, 31 additions and 5 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Camille Simon](https://github.com/camsim99)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; Remove Intel builders that were kept on stable until 3.50<br />
  <sub>[#197272](https://github.com/flutter/flutter/pull/197272) merged on November 30, 2026 &mdash; **Medium:** [2 comments](https://github.com/flutter/flutter/pull/197272) over 6 days, 0 additions and 374 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Inherit stdio for interactive pub commands<br />
  <sub>[#197534](https://github.com/flutter/flutter/pull/197534) merged on December 3, 2026 &mdash; **Medium:** [5 comments](https://github.com/flutter/flutter/pull/197534) over 5 days, 279 additions and 74 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[DevNexGen](https://github.com/XDevNexGen)** &mdash; Handle stale child indices in the accessibility bridge<br />
  <sub>[#197435](https://github.com/flutter/flutter/pull/197435) merged on December 3, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197435) over 6 days, 39 additions and 2 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Reid-Agent](https://github.com/reidbaker-agent)** &mdash; [skills] Pre-fill cherry-pick template, request reviewers, and update rerun guidance<br />
  <sub>[#196323](https://github.com/flutter/flutter/pull/196323) merged on December 4, 2026 &mdash; **Small:** [18 comments](https://github.com/flutter/flutter/pull/196323) over 3 weeks, 155 additions and 7 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Reid Baker](https://github.com/reidbaker), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [Impeller] Count pipeline uses once per pass and skip a pipeline that is already bound<br />
  <sub>[#197189](https://github.com/flutter/flutter/pull/197189) merged on December 3, 2026 &mdash; **Small:** [22 comments](https://github.com/flutter/flutter/pull/197189) over 1 week, 189 additions and 17 deletions in 15 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Mohit Mishra](https://github.com/mohitmishra786)** &mdash; [flutter_tools] Find Chromium on Linux when google-chrome is not on the PATH<br />
  <sub>[#197095](https://github.com/flutter/flutter/pull/197095) merged on December 3, 2026 &mdash; **Small:** [14 comments](https://github.com/flutter/flutter/pull/197095) over 1 week, 94 additions and 14 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Felix](https://github.com/flowhorn)** &mdash; [Impeller] Add sample-only 16-bit float formats (R16, RG16)<br />
  <sub>[#197328](https://github.com/flutter/flutter/pull/197328) merged on December 3, 2026 &mdash; **Small:** [18 comments](https://github.com/flutter/flutter/pull/197328) over 1 week, 195 additions and 5 deletions in 20 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [b-luk](https://github.com/b-luk)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [linux] Expose semantics expanded state to ATK<br />
  <sub>[#197679](https://github.com/flutter/flutter/pull/197679) merged on December 2, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/197679) over 1 day, 65 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Jhin Lee](https://github.com/leehack)** &mdash; [Linux] Report accessible node parent-relative extents<br />
  <sub>[#196877](https://github.com/flutter/flutter/pull/196877) merged on December 3, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/196877) over 2 weeks, 16 additions and 1 deletion in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Valentin Haudiquet](https://github.com/vhaudiquet)** &mdash; Patch atkversion.h in sysroots to add C linkage declarations<br />
  <sub>[#195883](https://github.com/flutter/flutter/pull/195883) merged on December 3, 2026 &mdash; **Small:** [12 comments](https://github.com/flutter/flutter/pull/195883) over 1 month, 41 additions and 8 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Joelle Mahfoud](https://github.com/joellemd)** &mdash; [Impeller] Fix blurred paths with advanced blend modes being clipped under a transform<br />
  <sub>[#197570](https://github.com/flutter/flutter/pull/197570) merged on December 1, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/flutter/pull/197570) over 1 day, 69 additions and 1 deletion in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [Jim Graham](https://github.com/flar)</sub><br />

* **[Yousof Selim](https://github.com/yeegz)** &mdash; [flutter_tools] Don't wrap output by default when run by an AI agent<br />
  <sub>[#197582](https://github.com/flutter/flutter/pull/197582) merged on December 3, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/197582) over 3 days, 64 additions and 3 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [linux] Keep accessible children in semantics traversal order<br />
  <sub>[#197724](https://github.com/flutter/flutter/pull/197724) merged on December 3, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197724) over 1 day, 82 additions and 5 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[leazer](https://github.com/super-lz)** &mdash; [iOS] Fix duplicate SMS autofill after marked-text commit<br />
  <sub>[#195149](https://github.com/flutter/flutter/pull/195149) merged on December 3, 2026 &mdash; **Small:** [20 comments](https://github.com/flutter/flutter/pull/195149) over 1 month, 32 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken), [LongCatIsLooong](https://github.com/LongCatIsLooong)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add bidirectional host RPCs and error contracts for tool extensions<br />
  <sub>[#197248](https://github.com/flutter/flutter/pull/197248) merged on December 3, 2026 &mdash; **Large:** [5 comments](https://github.com/flutter/flutter/pull/197248) over 1 week, 452 additions and 100 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [linux] Free accessibility nodes removed from the semantics tree<br />
  <sub>[#197676](https://github.com/flutter/flutter/pull/197676) merged on December 1, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/197676) over 18 hours, 149 additions and 2 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Joelle Mahfoud](https://github.com/joellemd)** &mdash; [Linux] Don't load a cursor with an empty name at startup<br />
  <sub>[#197005](https://github.com/flutter/flutter/pull/197005) merged on December 2, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197005) over 1 week, 8 additions and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [Linux] Release pressed keys when the view loses focus<br />
  <sub>[#197575](https://github.com/flutter/flutter/pull/197575) merged on November 30, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197575) over 13 hours, 135 additions and 0 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [linux] Fix ATK sensitive/enabled state for disabled widgets<br />
  <sub>[#197677](https://github.com/flutter/flutter/pull/197677) merged on December 1, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197677) over 18 hours, 16 additions and 16 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Luis Cardoza Bird](https://github.com/Crdzbird)** &mdash; Skip semantics configuration on attach when semantics is off<br />
  <sub>[#194557](https://github.com/flutter/flutter/pull/194557) merged on November 30, 2026 &mdash; **Small:** [20 comments](https://github.com/flutter/flutter/pull/194557) over 1 month, 51 additions and 9 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [YeungKC](https://github.com/YeungKC), [Hannah Jin](https://github.com/hannah-hyj)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add extension protocolVersion handshake and IO guards<br />
  <sub>[#197393](https://github.com/flutter/flutter/pull/197393) merged on December 3, 2026 &mdash; **Medium:** [3 comments](https://github.com/flutter/flutter/pull/197393) over 1 week, 330 additions and 10 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Create overlay layers on the raster thread<br />
  <sub>[#197691](https://github.com/flutter/flutter/pull/197691) merged on December 1, 2026 &mdash; **Small:** [12 comments](https://github.com/flutter/flutter/pull/197691) over 13 hours, 220 additions and 50 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Ramy Akin Saidi](https://github.com/RamyAkin)** &mdash; [tool] Detect missing libstdc++ in flutter doctor on Linux<br />
  <sub>[#195705](https://github.com/flutter/flutter/pull/195705) merged on December 3, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/195705) over 1 month, 97 additions and 0 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Veli Bacik](https://github.com/VB10)** &mdash; [flutter_tools] Add -n and -N short flags to flutter test<br />
  <sub>[#197273](https://github.com/flutter/flutter/pull/197273) merged on December 3, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/197273) over 1 week, 42 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [Ben Konyi](https://github.com/bkonyi), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [Flutter GPU] Run gpu_unittests with the host engine tests, and three small fixes<br />
  <sub>[#197187](https://github.com/flutter/flutter/pull/197187) merged on December 3, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197187) over 1 week, 86 additions and 6 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add ServiceTestHarness to package:flutter_tools_extension/testing.dart<br />
  <sub>[#194994](https://github.com/flutter/flutter/pull/194994) merged on December 5, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/194994) over 1 month, 180 additions and 0 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Avoid daemon device-polling terminations on adb failure and Windows Chromium version lookup, and exit cleanly on OS Errors 1450/1455<br />
  <sub>[#195084](https://github.com/flutter/flutter/pull/195084) merged on December 3, 2026 &mdash; **Medium:** [3 comments](https://github.com/flutter/flutter/pull/195084) over 1 month, 293 additions and 64 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Erio](https://github.com/chinaszzt)** &mdash; [Windows] Fix duplicated text when an IME composes on a non-composing model<br />
  <sub>[#192624](https://github.com/flutter/flutter/pull/192624) merged on December 4, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/flutter/pull/192624) over 2 months, 120 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Justin McCandless](https://github.com/justinmc), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; [web] Stop using dart.library.html to detect dart2wasm<br />
  <sub>[#197885](https://github.com/flutter/flutter/pull/197885) merged on December 4, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/flutter/pull/197885) over 4 hours, 16 additions and 11 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[randomizedcoder](https://github.com/randomizedcoder)** &mdash; [engine] Check JSON types in JsonMethodCodec decode<br />
  <sub>[#197618](https://github.com/flutter/flutter/pull/197618) merged on December 2, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/197618) over 2 days, 80 additions and 3 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [zxdan](https://github.com/zxdan-git)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [Impeller] Bind Metal resources through a flat cache<br />
  <sub>[#197188](https://github.com/flutter/flutter/pull/197188) merged on December 2, 2026 &mdash; **Medium:** [20 comments](https://github.com/flutter/flutter/pull/197188) over 1 week, 257 additions and 94 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Skip daemon version checks and read-only cache creates<br />
  <sub>[#195086](https://github.com/flutter/flutter/pull/195086) merged on December 1, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/195086) over 1 month, 112 additions and 8 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Fumio Saruki](https://github.com/famio)** &mdash; [flutter_tools] Stop cleaning iOS builds when switching between simulator, device, and build modes<br />
  <sub>[#195045](https://github.com/flutter/flutter/pull/195045) merged on December 1, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/195045) over 1 month, 206 additions and 11 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Victoria Ashworth](https://github.com/vashworth), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; [web] Cache backend image in _StaticEngineCodec across getNextFrame<br />
  <sub>[#197434](https://github.com/flutter/flutter/pull/197434) merged on December 1, 2026 &mdash; **Small:** [17 comments](https://github.com/flutter/flutter/pull/197434) over 5 days, 185 additions and 27 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Delete temporary SkPath in CanvasKit PathMetric.extractPath<br />
  <sub>[#197395](https://github.com/flutter/flutter/pull/197395) merged on December 3, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/197395) over 1 week, 106 additions and 1 deletion in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Support embedder API mode in scenario tests<br />
  <sub>[#197746](https://github.com/flutter/flutter/pull/197746) merged on December 4, 2026 &mdash; **Medium:** [10 comments](https://github.com/flutter/flutter/pull/197746) over 2 days, 279 additions and 68 deletions in 17 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Victoria Ashworth](https://github.com/vashworth)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; Average all measured frames in devicelab BlinkTraceSummary<br />
  <sub>[#197396](https://github.com/flutter/flutter/pull/197396) merged on December 1, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/flutter/pull/197396) over 6 days, 83 additions and 16 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Kevin Moore](https://github.com/kevmoo)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Pass callbacks to CreateTestSurfaceFrame<br />
  <sub>[#197750](https://github.com/flutter/flutter/pull/197750) merged on December 2, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197750) over 1 hour, 24 additions and 19 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Don't read flutterView on the raster thread<br />
  <sub>[#197759](https://github.com/flutter/flutter/pull/197759) merged on December 2, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197759) over 17 hours, 66 additions and 15 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; flutter_tools: Remove stale gen_snapshot TODO<br />
  <sub>[#197703](https://github.com/flutter/flutter/pull/197703) merged on December 1, 2026 &mdash; **Small:** [0 comments](https://github.com/flutter/flutter/pull/197703) over 4 hours, 2 additions and 3 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Support embedder API mode in run_tests.py<br />
  <sub>[#197693](https://github.com/flutter/flutter/pull/197693) merged on December 1, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/197693) over 12 hours, 96 additions and 13 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Report an error for nil platform views<br />
  <sub>[#197856](https://github.com/flutter/flutter/pull/197856) merged on December 4, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197856) over 16 hours, 84 additions and 2 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Mohellebi Abdessalem](https://github.com/AbdeMohlbi)** &mdash; Update outdated documentation reference from `withOpacity` to the now used `withValues` in `text_style.dart‎`<br />
  <sub>[#197296](https://github.com/flutter/flutter/pull/197296) merged on December 4, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197296) over 1 week, 1 addition and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Renzo Olivares](https://github.com/Renzo-Olivares)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Fix tests that fail in embedder API mode<br />
  <sub>[#197743](https://github.com/flutter/flutter/pull/197743) merged on December 2, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197743) over 3 hours, 14 additions and 25 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Daco Harkes](https://github.com/dcharkes)** &mdash; [native_assets] Roll hooks_runner to 2.0.0 and ffigen to 23.0.0<br />
  <sub>[#197864](https://github.com/flutter/flutter/pull/197864) merged on December 5, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197864) over 1 day, 13 additions and 13 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Liam Appelbe](https://github.com/liamappelbe), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; macOS: Correct removal TODO for NSPopover mouse event<br />
  <sub>[#197672](https://github.com/flutter/flutter/pull/197672) merged on December 1, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197672) over 1 hour, 3 additions and 3 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; Remove redundant tool_integration_tests_*_7 builders<br />
  <sub>[#197744](https://github.com/flutter/flutter/pull/197744) merged on December 2, 2026 &mdash; **Small:** [0 comments](https://github.com/flutter/flutter/pull/197744) over 3 hours, 0 additions and 196 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Test the embedder API launch argument<br />
  <sub>[#197681](https://github.com/flutter/flutter/pull/197681) merged on December 1, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197681) over 15 hours, 43 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[John "codefu" McDole](https://github.com/jtmcdole)** &mdash; ci(cleanup): bringup-cleanup<br />
  <sub>[#197708](https://github.com/flutter/flutter/pull/197708) merged on December 1, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197708) over 1 hour, 0 additions and 11 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Zachary Anderson](https://github.com/zanderso)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; tool: Add --enable-embedder-api to flutter test<br />
  <sub>[#197680](https://github.com/flutter/flutter/pull/197680) merged on December 1, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197680) over 35 minutes, 43 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Mohellebi Abdessalem](https://github.com/AbdeMohlbi)** &mdash; Fix analysis pattern in the framework's `analysis_options.yaml`<br />
  <sub>[#197448](https://github.com/flutter/flutter/pull/197448) merged on December 3, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197448) over 1 week, 1 addition and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Renzo Olivares](https://github.com/Renzo-Olivares)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Fix Flutter imports in generated Swift header<br />
  <sub>[#197853](https://github.com/flutter/flutter/pull/197853) merged on December 4, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197853) over 17 hours, 40 additions and 3 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Fix platform view a11y deallocation tests<br />
  <sub>[#197855](https://github.com/flutter/flutter/pull/197855) merged on December 4, 2026 &mdash; **Small:** [0 comments](https://github.com/flutter/flutter/pull/197855) over 16 hours, 10 additions and 6 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Justin McCandless](https://github.com/justinmc)** &mdash; Fix none-null typo<br />
  <sub>[#197647](https://github.com/flutter/flutter/pull/197647) merged on December 3, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197647) over 2 days, 1 addition and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Navaron Bracke](https://github.com/navaronbracke)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Test submitting a platform view frame with an overlay<br />
  <sub>[#197417](https://github.com/flutter/flutter/pull/197417) merged on November 30, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197417) over 4 days, 80 additions and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; macOS: Report an error for nil platform views<br />
  <sub>[#197857](https://github.com/flutter/flutter/pull/197857) merged on December 6, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/197857) over 3 days, 54 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Justin McCandless](https://github.com/justinmc)** &mdash; Triage label flow exception for pigeon<br />
  <sub>[#197959](https://github.com/flutter/flutter/pull/197959) merged on December 4, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197959) over 20 minutes, 1 addition and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [Tarrin Neal](https://github.com/tarrinneal), [gemini-code-assist](https://github.com/apps/gemini-code-assist)</sub><br />

* **[walley892](https://github.com/walley892)** &mdash; [Impeller] Pack SubpixelGlyph hash fields into a single word<br />
  <sub>[#197674](https://github.com/flutter/flutter/pull/197674) merged on December 2, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197674) over 22 hours, 144 additions and 6 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; Restore 3.47.8 and 3.47.9 CHANGELOG.md entries<br />
  <sub>[#197029](https://github.com/flutter/flutter/pull/197029) merged on November 30, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197029) over 1 week, 14 additions and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jackson Gardner](https://github.com/eyebrowsoffire)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [engine] Use Dart_SetServiceServerStateCallback in DartServiceIsolate<br />
  <sub>[#197478](https://github.com/flutter/flutter/pull/197478) merged on December 2, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/197478) over 5 days, 120 additions and 16 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Forward optional appId in DeviceService.startLogStream<br />
  <sub>[#197623](https://github.com/flutter/flutter/pull/197623) merged on December 3, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197623) over 3 days, 146 additions and 14 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [linux] Use semantics heading level for accessibility headings<br />
  <sub>[#196758](https://github.com/flutter/flutter/pull/196758) merged on November 30, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/flutter/pull/196758) over 1 week, 66 additions and 2 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae), [paul-geoghegan](https://github.com/paul-geoghegan)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; [web] Enable WebAssembly by default on Safari and Firefox<br />
  <sub>[#197741](https://github.com/flutter/flutter/pull/197741) merged on December 4, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197741) over 2 days, 66 additions and 40 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Mouad Debbar](https://github.com/mdebbar)** &mdash; [web] Apply `enterkeyhint`, `inputmode`, and autofill `tabIndex = -1`<br />
  <sub>[#197241](https://github.com/flutter/flutter/pull/197241) merged on November 30, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197241) over 6 days, 172 additions and 57 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [zhongliugo](https://github.com/flutter-zl)</sub><br />

* **[Mouad Debbar](https://github.com/mdebbar)** &mdash; [web] Skip surface rasterization when a frame has no pictures<br />
  <sub>[#197947](https://github.com/flutter/flutter/pull/197947) merged on December 4, 2026 &mdash; **Small:** [0 comments](https://github.com/flutter/flutter/pull/197947) over 5 hours, 97 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; Reland [tool][engine] Enable experimental VM service by default<br />
  <sub>[#197714](https://github.com/flutter/flutter/pull/197714) merged on December 1, 2026 &mdash; **Extra large:** [4 comments](https://github.com/flutter/flutter/pull/197714) over 5 hours, 2418 additions and 110 deletions in 53 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [Fuchsia] Migrate `dart_runner` off legacy `dart:vmservice_io`<br />
  <sub>[#197758](https://github.com/flutter/flutter/pull/197758) merged on December 3, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197758) over 1 day, 127 additions and 134 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Reid-Agent](https://github.com/reidbaker-agent)** &mdash; [flutter_tools] Build plugin example apps with android.newDsl and android.builtInKotlin<br />
  <sub>[#197709](https://github.com/flutter/flutter/pull/197709) merged on December 2, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197709) over 1 day, 87 additions and 8 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matt Boetger](https://github.com/mboetger), [Reid Baker](https://github.com/reidbaker)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [Linux] Don't take the render context on the platform thread<br />
  <sub>[#197420](https://github.com/flutter/flutter/pull/197420) merged on December 1, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197420) over 6 days, 27 additions and 2 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; Reland: iOS: Don't hold UIViews in OverlayLayerPool<br />
  <sub>[#197662](https://github.com/flutter/flutter/pull/197662) merged on December 1, 2026 &mdash; **Large:** [19 comments](https://github.com/flutter/flutter/pull/197662) over 2 hours, 407 additions and 305 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[gaaclarke](https://github.com/gaaclarke)** &mdash; [tools] Remove the stale dart_use_fallback_root_certificates gn arg<br />
  <sub>[#197835](https://github.com/flutter/flutter/pull/197835) merged on December 5, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197835) over 2 days, 0 additions and 4 deletions in 1 file</sub><br />
  <sub>Reviewed by: [Andy Wolff](https://github.com/andywolff)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Use @class for FlutterPlatformViewsController<br />
  <sub>[#197833](https://github.com/flutter/flutter/pull/197833) merged on December 3, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197833) over 5 hours, 12 additions and 5 deletions in 11 files</sub><br />
  <sub>Reviewed by: [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Extract FlutterViewEngineDelegate header<br />
  <sub>[#197832](https://github.com/flutter/flutter/pull/197832) merged on December 3, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197832) over 5 hours, 39 additions and 21 deletions in 7 files</sub><br />
  <sub>Reviewed by: [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Remove unused include<br />
  <sub>[#197828](https://github.com/flutter/flutter/pull/197828) merged on December 3, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197828) over 2 hours, 0 additions and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [Jenn Magder](https://github.com/jmagman)</sub><br />

* **[Lau Ching Jun](https://github.com/chingjun)** &mdash; [flutter_tools] Extract PubAndToolingCommandMixin from FlutterCommand<br />
  <sub>[#197847](https://github.com/flutter/flutter/pull/197847) merged on December 4, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/197847) over 1 day, 170 additions and 91 deletions in 8 files</sub><br />
  <sub>Reviewed by: [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; Revert "iOS: Don't hold UIViews in OverlayLayerPool (#197581)"<br />
  <sub>[#197651](https://github.com/flutter/flutter/pull/197651) merged on December 1, 2026 &mdash; **Large:** [5 comments](https://github.com/flutter/flutter/pull/197651) over 6 minutes, 247 additions and 427 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[flutteractionsbot](https://github.com/flutteractionsbot)** &mdash; Sync CHANGELOG.md from stable<br />
  <sub>[#197972](https://github.com/flutter/flutter/pull/197972) merged on December 5, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197972) over 1 hour, 10 additions and 14 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [walley892](https://github.com/walley892)</sub><br />

* **[Matthew Kosarek](https://github.com/mattkae)** &mdash; Revert "Use PE/COFF AOT snapshots for Windows x64 (#187594)"<br />
  <sub>[#197883](https://github.com/flutter/flutter/pull/197883) merged on December 4, 2026 &mdash; **Large:** [1 comment](https://github.com/flutter/flutter/pull/197883) over 20 hours, 51 additions and 475 deletions in 18 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; Revert "Reland [tool][engine] Enable experimental VM service by default"<br />
  <sub>[#197616](https://github.com/flutter/flutter/pull/197616) merged on December 1, 2026 &mdash; **Extra large:** [2 comments](https://github.com/flutter/flutter/pull/197616) over 10 hours, 108 additions and 2275 deletions in 48 files</sub><br />
  <sub>Reviewed by: [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Matthew Kosarek](https://github.com/mattkae)** &mdash; Reland: Windows: fix for popup descendent of popup closing the whole tree when the 2nd popup gains focus<br />
  <sub>[#197595](https://github.com/flutter/flutter/pull/197595) merged on December 3, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197595) over 3 days, 108 additions and 7 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell)</sub><br />

</details>

### November 21, 2026 to November 27, 2026

<details>
<summary>79 commits...</summary>

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Support standalone UI packages in gen-l10n<br />
  <sub>[#194500](https://github.com/flutter/flutter/pull/194500) merged on November 23, 2026 &mdash; **Medium:** [13 comments](https://github.com/flutter/flutter/pull/194500) over 1 month, 381 additions and 14 deletions in 8 files</sub><br />
  <sub>Reviewed by: [Jenn Magder](https://github.com/jmagman), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />

* **[Sujeong Choi](https://github.com/sujeong000)** &mdash; [Windows] Fix Korean 3-beolsik IME dropping space, digits and punctuation<br />
  <sub>[#194270](https://github.com/flutter/flutter/pull/194270) merged on November 25, 2026 &mdash; **Large:** [35 comments](https://github.com/flutter/flutter/pull/194270) over 1 month, 723 additions and 16 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Jiyad Ahammad](https://github.com/JiyadAhammad)** &mdash; [framework] Fix DraggableScrollableSheet '_hold == null' assertion when touch lifts during snap<br />
  <sub>[#195771](https://github.com/flutter/flutter/pull/195771) merged on November 24, 2026 &mdash; **Large:** [84 comments](https://github.com/flutter/flutter/pull/195771) over 3 weeks, 572 additions and 79 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Navaron Bracke](https://github.com/navaronbracke), [Victor Sanni](https://github.com/victorsanni)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [tool][engine] Enable experimental VM service by default<br />
  <sub>[#190100](https://github.com/flutter/flutter/pull/190100) merged on November 26, 2026 &mdash; **Extra large:** [56 comments](https://github.com/flutter/flutter/pull/190100) over 4 months, 2052 additions and 108 deletions in 45 files</sub><br />
  <sub>Reviewed by: [Matej Knopp](https://github.com/knopp), [gaaclarke](https://github.com/gaaclarke), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jessy Yameogo](https://github.com/jyameo), [Victoria Ashworth](https://github.com/vashworth)</sub><br />

* **[Abdelaziz Mahdy](https://github.com/abdelaziz-mahdy)** &mdash; [macOS] Fix back buffer cache returning a wrong-size surface (Impeller null deref in Canvas::SetupRenderPass)<br />
  <sub>[#192522](https://github.com/flutter/flutter/pull/192522) merged on November 23, 2026 &mdash; **Small:** [19 comments](https://github.com/flutter/flutter/pull/192522) over 2 months, 143 additions and 3 deletions in 5 files</sub><br />
  <sub>Reviewed by: [David Londoño](https://github.com/hayward-davidlondono), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matej Knopp](https://github.com/knopp), [Chris Bracken](https://github.com/cbracken)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; Fix desktop apps installing to the system prefix after a failed build<br />
  <sub>[#196482](https://github.com/flutter/flutter/pull/196482) merged on November 24, 2026 &mdash; **Large:** [3 comments](https://github.com/flutter/flutter/pull/196482) over 1 week, 467 additions and 285 deletions in 35 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[shinofara](https://github.com/shinofara)** &mdash; Fix null check crash in flushSemantics from a stale ancestor geometry cache<br />
  <sub>[#192724](https://github.com/flutter/flutter/pull/192724) merged on November 24, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/flutter/pull/192724) over 2 months, 116 additions and 9 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Hannah Jin](https://github.com/hannah-hyj)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; [flutter_tools] Fix web compiler output tracking in web builds<br />
  <sub>[#196563](https://github.com/flutter/flutter/pull/196563) merged on November 24, 2026 &mdash; **Large:** [31 comments](https://github.com/flutter/flutter/pull/196563) over 1 week, 1184 additions and 263 deletions in 10 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Share Depfile in flutter_tools_core and make BuildTarget.targetPlatform optional<br />
  <sub>[#194965](https://github.com/flutter/flutter/pull/194965) merged on November 25, 2026 &mdash; **Large:** [23 comments](https://github.com/flutter/flutter/pull/194965) over 1 month, 755 additions and 124 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add ProjectExtensionFinder and ExtensionKernelCompiler<br />
  <sub>[#194772](https://github.com/flutter/flutter/pull/194772) merged on November 25, 2026 &mdash; **Extra large:** [29 comments](https://github.com/flutter/flutter/pull/194772) over 1 month, 2626 additions and 9 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; [Linux] Fix deadlock presenting to a Wayland subsurface<br />
  <sub>[#196945](https://github.com/flutter/flutter/pull/196945) merged on November 24, 2026 &mdash; **Medium:** [27 comments](https://github.com/flutter/flutter/pull/196945) over 5 days, 263 additions and 62 deletions in 9 files</sub><br />
  <sub>Reviewed by: [Lukas Klingsbo](https://github.com/spydon), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[criskell](https://github.com/criskell)** &mdash; Fix physical path leakage in dart_plugin_registrant URI<br />
  <sub>[#192218](https://github.com/flutter/flutter/pull/192218) merged on November 28, 2026 &mdash; **Small:** [34 comments](https://github.com/flutter/flutter/pull/192218) over 2 months, 104 additions and 15 deletions in 2 files</sub><br />
  <sub>Reviewed by: [Lau Ching Jun](https://github.com/chingjun), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Matthew Kosarek](https://github.com/mattkae)** &mdash; Windows: fix for popup descendent of popup closing the whole tree when the 2nd popup gains focus<br />
  <sub>[#196911](https://github.com/flutter/flutter/pull/196911) merged on November 27, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/flutter/pull/196911) over 1 week, 103 additions and 6 deletions in 3 files</sub><br />
  <sub>Reviewed by: [Ben Konyi](https://github.com/bkonyi), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Robert Ancell](https://github.com/robert-ancell)</sub><br />

* **[Bilal Khan](https://github.com/BilalWalker)** &mdash; [flutter_tools] Check that dartaotruntime can run before starting the frontend server<br />
  <sub>[#194206](https://github.com/flutter/flutter/pull/194206) merged on November 24, 2026 &mdash; **Small:** [19 comments](https://github.com/flutter/flutter/pull/194206) over 1 month, 208 additions and 41 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jenn Magder](https://github.com/jmagman), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Ishaq Hassan](https://github.com/ishaquehassan)** &mdash; Print the Intel Mac deprecation warning on every command<br />
  <sub>[#194071](https://github.com/flutter/flutter/pull/194071) merged on November 25, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/flutter/pull/194071) over 1 month, 104 additions and 60 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; [web] Retain queued scene pictures via ContainerLayer render pinning<br />
  <sub>[#196748](https://github.com/flutter/flutter/pull/196748) merged on November 25, 2026 &mdash; **Large:** [15 comments](https://github.com/flutter/flutter/pull/196748) over 1 week, 563 additions and 15 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Lukas Klingsbo](https://github.com/spydon)** &mdash; [Flutter GPU] Expose the maximum render target size<br />
  <sub>[#196640](https://github.com/flutter/flutter/pull/196640) merged on November 23, 2026 &mdash; **Small:** [14 comments](https://github.com/flutter/flutter/pull/196640) over 1 week, 81 additions and 0 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Brandon DeRosier](https://github.com/bdero), [Andy Wolff](https://github.com/andywolff)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; [web] Release ImageSource on GC and fix Picture finalizer cycles<br />
  <sub>[#197245](https://github.com/flutter/flutter/pull/197245) merged on November 24, 2026 &mdash; **Large:** [20 comments](https://github.com/flutter/flutter/pull/197245) over 21 hours, 971 additions and 71 deletions in 16 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [Tool] Add regression test for Dart SDK archive extraction in update_dart_sdk<br />
  <sub>[#192447](https://github.com/flutter/flutter/pull/192447) merged on November 29, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/192447) over 2 months, 209 additions and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Do not print analytics consent message in machine mode<br />
  <sub>[#194504](https://github.com/flutter/flutter/pull/194504) merged on November 27, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/194504) over 1 month, 75 additions and 1 deletion in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Danny Tuppeny](https://github.com/DanTup)</sub><br />

* **[Jaime Blasco](https://github.com/jamesblasco)** &mdash; [web] Preserve fill rules from path operations<br />
  <sub>[#195971](https://github.com/flutter/flutter/pull/195971) merged on November 24, 2026 &mdash; **Small:** [31 comments](https://github.com/flutter/flutter/pull/195971) over 2 weeks, 89 additions and 7 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Add structured extension.log notifications for tool extensions<br />
  <sub>[#196714](https://github.com/flutter/flutter/pull/196714) merged on November 25, 2026 &mdash; **Large:** [13 comments](https://github.com/flutter/flutter/pull/196714) over 1 week, 646 additions and 5 deletions in 7 files</sub><br />
  <sub>Reviewed by: [Loïc Sharma](https://github.com/loic-sharma), [gemini-code-assist](https://github.com/apps/gemini-code-assist)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Delete globals.dart and context_runner.dart<br />
  <sub>[#196095](https://github.com/flutter/flutter/pull/196095) merged on November 24, 2026 &mdash; **Large:** [4 comments](https://github.com/flutter/flutter/pull/196095) over 2 weeks, 503 additions and 886 deletions in 16 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Fix flutter drive device selection for unsupported project platforms<br />
  <sub>[#192444](https://github.com/flutter/flutter/pull/192444) merged on November 29, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/192444) over 2 months, 173 additions and 15 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Sam Rawlins](https://github.com/srawlins)** &mdash; Add trust gate flags for "flutter analyze"<br />
  <sub>[#196415](https://github.com/flutter/flutter/pull/196415) merged on November 26, 2026 &mdash; **Medium:** [11 comments](https://github.com/flutter/flutter/pull/196415) over 2 weeks, 435 additions and 12 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jessy Yameogo](https://github.com/jyameo), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Validate ARB placeholder names and exit with ToolExit when dart format fails in generateLocalizations<br />
  <sub>[#195911](https://github.com/flutter/flutter/pull/195911) merged on November 29, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/195911) over 3 weeks, 140 additions and 5 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Do not crash if buildXcodeProject temporary directory is deleted before cleanup<br />
  <sub>[#195918](https://github.com/flutter/flutter/pull/195918) merged on November 24, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/195918) over 3 weeks, 214 additions and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jessy Yameogo](https://github.com/jyameo), [Victoria Ashworth](https://github.com/vashworth)</sub><br />

* **[Bilal Khan](https://github.com/BilalWalker)** &mdash; [flutter_tools] Handle stdin write errors when starting the resident compiler<br />
  <sub>[#197454](https://github.com/flutter/flutter/pull/197454) merged on November 29, 2026 &mdash; **Small:** [14 comments](https://github.com/flutter/flutter/pull/197454) over 3 days, 101 additions and 5 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Joel Winarske](https://github.com/jwinarske)** &mdash; Run the shared Vulkan embedder tests under Impeller as well as Skia<br />
  <sub>[#193004](https://github.com/flutter/flutter/pull/193004) merged on November 24, 2026 &mdash; **Small:** [25 comments](https://github.com/flutter/flutter/pull/193004) over 2 months, 132 additions and 17 deletions in 13 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Composite platform views from layers in tests<br />
  <sub>[#197021](https://github.com/flutter/flutter/pull/197021) merged on November 23, 2026 &mdash; **Medium:** [7 comments](https://github.com/flutter/flutter/pull/197021) over 3 days, 125 additions and 337 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Move platform view frame state to IOSExternalViewEmbedder<br />
  <sub>[#197362](https://github.com/flutter/flutter/pull/197362) merged on November 25, 2026 &mdash; **Medium:** [21 comments](https://github.com/flutter/flutter/pull/197362) over 19 hours, 113 additions and 217 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Mohellebi Abdessalem](https://github.com/AbdeMohlbi)** &mdash; Fix some `parameter_assignments` warnings<br />
  <sub>[#196815](https://github.com/flutter/flutter/pull/196815) merged on November 24, 2026 &mdash; **Small:** [31 comments](https://github.com/flutter/flutter/pull/196815) over 1 week, 75 additions and 76 deletions in 10 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [chunhtai](https://github.com/chunhtai)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Ignore platform messages after the engine is destroyed<br />
  <sub>[#197310](https://github.com/flutter/flutter/pull/197310) merged on November 25, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/197310) over 12 hours, 41 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Remove last remaining context.get calls in lib/<br />
  <sub>[#197253](https://github.com/flutter/flutter/pull/197253) merged on November 25, 2026 &mdash; **Extra large:** [4 comments](https://github.com/flutter/flutter/pull/197253) over 1 day, 21097 additions and 23242 deletions in 396 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Delete AppContext and legacy test context shims<br />
  <sub>[#197412](https://github.com/flutter/flutter/pull/197412) merged on November 27, 2026 &mdash; **Extra large:** [2 comments](https://github.com/flutter/flutter/pull/197412) over 1 day, 511 additions and 2777 deletions in 68 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Andy Wolff](https://github.com/andywolff)** &mdash; [Impeller] Subtract global pass position from backdrop filter local-to-pass transform<br />
  <sub>[#197324](https://github.com/flutter/flutter/pull/197324) merged on November 25, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197324) over 23 hours, 65 additions and 4 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Remove testWithoutContext in favor of test<br />
  <sub>[#197259](https://github.com/flutter/flutter/pull/197259) merged on November 25, 2026 &mdash; **Extra large:** [5 comments](https://github.com/flutter/flutter/pull/197259) over 1 day, 20249 additions and 22258 deletions in 383 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Unify missing and corrupted SDK cache ToolExit messages<br />
  <sub>[#197357](https://github.com/flutter/flutter/pull/197357) merged on November 29, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197357) over 5 days, 194 additions and 43 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Migrate resident runner, hot/cold, and TestBed tests off testUsingContext<br />
  <sub>[#197256](https://github.com/flutter/flutter/pull/197256) merged on November 25, 2026 &mdash; **Extra large:** [7 comments](https://github.com/flutter/flutter/pull/197256) over 1 day, 8082 additions and 9329 deletions in 14 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Migrate create, packages, upgrade, runner, and args tests off testUsingContext<br />
  <sub>[#197255](https://github.com/flutter/flutter/pull/197255) merged on November 25, 2026 &mdash; **Extra large:** [2 comments](https://github.com/flutter/flutter/pull/197255) over 1 day, 3292 additions and 3762 deletions in 13 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Migrate Darwin platform and build command tests off testUsingContext<br />
  <sub>[#197254](https://github.com/flutter/flutter/pull/197254) merged on November 25, 2026 &mdash; **Extra large:** [1 comment](https://github.com/flutter/flutter/pull/197254) over 1 day, 6900 additions and 9290 deletions in 17 files</sub><br />
  <sub>Reviewed by: [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Victoria Ashworth](https://github.com/vashworth)** &mdash; Upgrade CI to Xcode 27.2<br />
  <sub>[#196807](https://github.com/flutter/flutter/pull/196807) merged on November 24, 2026 &mdash; **Medium:** [3 comments](https://github.com/flutter/flutter/pull/196807) over 6 days, 238 additions and 238 deletions in 50 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken), [Jenn Magder](https://github.com/jmagman)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Extract PlatformDebuggingOptions and move WebDebugConfig<br />
  <sub>[#197229](https://github.com/flutter/flutter/pull/197229) merged on November 24, 2026 &mdash; **Large:** [7 comments](https://github.com/flutter/flutter/pull/197229) over 1 day, 549 additions and 448 deletions in 26 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Migrate Android, desktop, and web build tests off testUsingContext<br />
  <sub>[#197252](https://github.com/flutter/flutter/pull/197252) merged on November 25, 2026 &mdash; **Extra large:** [1 comment](https://github.com/flutter/flutter/pull/197252) over 1 day, 3373 additions and 3964 deletions in 17 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Migrate build target and native assets tests off testUsingContext<br />
  <sub>[#197246](https://github.com/flutter/flutter/pull/197246) merged on November 25, 2026 &mdash; **Extra large:** [1 comment](https://github.com/flutter/flutter/pull/197246) over 1 day, 3335 additions and 3997 deletions in 26 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Harden extension diagnostics models and RPC failure handling<br />
  <sub>[#196233](https://github.com/flutter/flutter/pull/196233) merged on November 23, 2026 &mdash; **Large:** [10 comments](https://github.com/flutter/flutter/pull/196233) over 2 weeks, 1155 additions and 240 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Migrate widget preview, asset, plugin, compiler, and device tests off testUsingContext<br />
  <sub>[#197257](https://github.com/flutter/flutter/pull/197257) merged on November 25, 2026 &mdash; **Extra large:** [2 comments](https://github.com/flutter/flutter/pull/197257) over 1 day, 4209 additions and 5687 deletions in 25 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Consolidate ToolDependencies.bootstrap builders and require extension managers<br />
  <sub>[#196388](https://github.com/flutter/flutter/pull/196388) merged on November 23, 2026 &mdash; **Large:** [2 comments](https://github.com/flutter/flutter/pull/196388) over 1 week, 239 additions and 504 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Migrate hermetic command tests off testUsingContext<br />
  <sub>[#197250](https://github.com/flutter/flutter/pull/197250) merged on November 25, 2026 &mdash; **Extra large:** [2 comments](https://github.com/flutter/flutter/pull/197250) over 1 day, 5427 additions and 6762 deletions in 13 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Robert Ancell](https://github.com/robert-ancell)** &mdash; Fix Orca flat review in Linux accessibility<br />
  <sub>[#196338](https://github.com/flutter/flutter/pull/196338) merged on November 23, 2026 &mdash; **Small:** [19 comments](https://github.com/flutter/flutter/pull/196338) over 1 week, 244 additions and 5 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[August](https://github.com/Gustl22)** &mdash; [Impeller] Fix Windows build with MSVC 14.52: std::modf is [[nodiscard]]<br />
  <sub>[#193413](https://github.com/flutter/flutter/pull/193413) merged on November 24, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/flutter/pull/193413) over 1 month, 1 addition and 3 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Gray Mackall](https://github.com/gmackall)** &mdash; Add Settings::frame_built_callback for UI frame build timings<br />
  <sub>[#197213](https://github.com/flutter/flutter/pull/197213) merged on November 23, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197213) over 3 hours, 232 additions and 7 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Harry Terkelsen](https://github.com/harryterkelsen)** &mdash; Reply null asynchronously to ignored web platform messages and unskip missing-asset tests<br />
  <sub>[#197267](https://github.com/flutter/flutter/pull/197267) merged on November 25, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197267) over 1 day, 184 additions and 11 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Pass composition order NSArray instead of std::vector<br />
  <sub>[#197418](https://github.com/flutter/flutter/pull/197418) merged on November 26, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/flutter/pull/197418) over 3 hours, 15 additions and 21 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LongCatIsLooong](https://github.com/LongCatIsLooong)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; Regenerate tool_test_durations.json<br />
  <sub>[#197261](https://github.com/flutter/flutter/pull/197261) merged on November 24, 2026 &mdash; **Large:** [3 comments](https://github.com/flutter/flutter/pull/197261) over 5 hours, 295 additions and 295 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; Increase number of 'Linux tool_integration_tests' subshards<br />
  <sub>[#197262](https://github.com/flutter/flutter/pull/197262) merged on November 24, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197262) over 5 hours, 261 additions and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Check the presented composition order in platform view tests<br />
  <sub>[#197302](https://github.com/flutter/flutter/pull/197302) merged on November 24, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197302) over 12 hours, 20 additions and 19 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; Run uiscene_plugin_lifecycle_test_ios on arm64 bots<br />
  <sub>[#197251](https://github.com/flutter/flutter/pull/197251) merged on November 29, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/197251) over 6 days, 1 addition and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Remove engine includes from the platform views controller headers<br />
  <sub>[#197429](https://github.com/flutter/flutter/pull/197429) merged on November 26, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197429) over 19 hours, 31 additions and 19 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LongCatIsLooong](https://github.com/LongCatIsLooong)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; Run tool_integration_tests app tests in one subshard instead of all of them<br />
  <sub>[#197264](https://github.com/flutter/flutter/pull/197264) merged on November 24, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197264) over 5 hours, 21 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Don't clear raster thread state in platform views reset<br />
  <sub>[#197025](https://github.com/flutter/flutter/pull/197025) merged on November 23, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/197025) over 3 days, 49 additions and 16 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Gray Mackall](https://github.com/gmackall)** &mdash; [flutter_tools] Use refreshed FlutterVersion for flutter doctor feature flags<br />
  <sub>[#196944](https://github.com/flutter/flutter/pull/196944) merged on November 24, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/196944) over 5 days, 122 additions and 3 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; Remove Mac run_debug_test_macos<br />
  <sub>[#197271](https://github.com/flutter/flutter/pull/197271) merged on November 29, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/197271) over 5 days, 0 additions and 19 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Submit platform view frames from IOSExternalViewEmbedder<br />
  <sub>[#197411](https://github.com/flutter/flutter/pull/197411) merged on November 26, 2026 &mdash; **Large:** [7 comments](https://github.com/flutter/flutter/pull/197411) over 3 hours, 288 additions and 262 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Daco Harkes](https://github.com/dcharkes)** &mdash; [Windows] Fix MASM flags in Windows GN `tool("asm")`<br />
  <sub>[#197464](https://github.com/flutter/flutter/pull/197464) merged on November 26, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/flutter/pull/197464) over 2 hours, 7 additions and 9 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Slava Egorov](https://github.com/mraleph)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; iOS: Drive platform view tests through IOSExternalViewEmbedder<br />
  <sub>[#197263](https://github.com/flutter/flutter/pull/197263) merged on November 24, 2026 &mdash; **Medium:** [3 comments](https://github.com/flutter/flutter/pull/197263) over 5 hours, 167 additions and 199 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LouiseHsu](https://github.com/LouiseHsu)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Pass featureFlags in localizations_test.dart<br />
  <sub>[#197269](https://github.com/flutter/flutter/pull/197269) merged on November 24, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/197269) over 3 hours, 1 addition and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jenn Magder](https://github.com/jmagman)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Write flutter test native_assets.json outside targetDir<br />
  <sub>[#196300](https://github.com/flutter/flutter/pull/196300) merged on November 24, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/196300) over 2 weeks, 44 additions and 54 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Daco Harkes](https://github.com/dcharkes)</sub><br />

* **[Keerti Parthasarathy](https://github.com/keertip)** &mdash; [flutter tools] Pass --client-id=flutter-analyze to the analysis server<br />
  <sub>[#197227](https://github.com/flutter/flutter/pull/197227) merged on November 23, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/flutter/pull/197227) over 4 hours, 24 additions and 0 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Phil Quitslund](https://github.com/pq), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; Reland [tool][engine] Enable experimental VM service by default<br />
  <sub>[#197483](https://github.com/flutter/flutter/pull/197483) merged on November 27, 2026 &mdash; **Extra large:** [3 comments](https://github.com/flutter/flutter/pull/197483) over 21 hours, 2275 additions and 108 deletions in 48 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jessy Yameogo](https://github.com/jyameo)</sub><br />

* **[LouiseHsu](https://github.com/LouiseHsu)** &mdash; Bump customer tests to pick up material_ui cache extent test updates<br />
  <sub>[#197266](https://github.com/flutter/flutter/pull/197266) merged on November 24, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197266) over 23 hours, 1 addition and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Strip embedded credentials from repository URLs<br />
  <sub>[#197219](https://github.com/flutter/flutter/pull/197219) merged on November 25, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/197219) over 1 day, 282 additions and 7 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Victor Sanni](https://github.com/victorsanni)** &mdash; Update viewInsets docs for translucent and rounded system UI<br />
  <sub>[#196355](https://github.com/flutter/flutter/pull/196355) merged on November 24, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/flutter/pull/196355) over 1 week, 60 additions and 19 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [chunhtai](https://github.com/chunhtai)</sub><br />

* **[Danny Tuppeny](https://github.com/DanTup)** &mdash; Add `mingit` to PATH in `dart.bat`, matching `flutter.bat` and `flutter-dev.bat`<br />
  <sub>[#197390](https://github.com/flutter/flutter/pull/197390) merged on November 27, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/flutter/pull/197390) over 1 day, 73 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[chunhtai](https://github.com/chunhtai)** &mdash; Migrate function type define to use the dart style define<br />
  <sub>[#197419](https://github.com/flutter/flutter/pull/197419) merged on November 26, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/197419) over 3 hours, 11 additions and 8 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kevin Moore](https://github.com/kevmoo)</sub><br />

* **[Mohammed Al-Samarraie](https://github.com/mohamedalsamrai)** &mdash; [Impeller] Skip mipmaps for decoded images that are resized on the GPU<br />
  <sub>[#197013](https://github.com/flutter/flutter/pull/197013) merged on November 25, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197013) over 5 days, 80 additions and 9 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Ben Konyi](https://github.com/bkonyi)** &mdash; [flutter_tools] Remove remaining globals and AppContext references<br />
  <sub>[#197525](https://github.com/flutter/flutter/pull/197525) merged on November 29, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/flutter/pull/197525) over 2 days, 4 additions and 36 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Lau Ching Jun](https://github.com/chingjun)</sub><br />

* **[Ryan Macnak](https://github.com/rmacnak-google)** &mdash; Prepare create_updated_flutter_deps.py for Dart DEPS modernization.<br />
  <sub>[#196910](https://github.com/flutter/flutter/pull/196910) merged on November 23, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/flutter/pull/196910) over 4 days, 16 additions and 2 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Alexander Aprelev](https://github.com/aam)</sub><br />

* **[Chris Bracken](https://github.com/cbracken)** &mdash; Revert "Fix physical path leakage in dart_plugin_registrant URI (#192218)"<br />
  <sub>[#197568](https://github.com/flutter/flutter/pull/197568) merged on November 29, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/flutter/pull/197568) over 28 minutes, 15 additions and 104 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Gray Mackall](https://github.com/gmackall)</sub><br />

</details>

### November 14, 2026 to November 20, 2026

<details>
<summary>4 commits...</summary>

* **[Joel Winarske](https://github.com/jwinarske)** &mdash; Make an Impeller render target from a Vulkan backing store<br />
  <sub>[#193003](https://github.com/flutter/flutter/pull/193003) merged on November 21, 2026 &mdash; **Large:** [55 comments](https://github.com/flutter/flutter/pull/193003) over 2 months, 516 additions and 23 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Mehmet Bahadır Güngör](https://github.com/mehmetbahadirgungor)** &mdash; [flutter_tools] Preserve rolling log buffer for Chromium crash diagnostics<br />
  <sub>[#196037](https://github.com/flutter/flutter/pull/196037) merged on November 21, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/flutter/pull/196037) over 2 weeks, 207 additions and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[walley892](https://github.com/walley892)** &mdash; Persist the vulkan shader cache on teardown<br />
  <sub>[#197017](https://github.com/flutter/flutter/pull/197017) merged on November 21, 2026 &mdash; **Small:** [23 comments](https://github.com/flutter/flutter/pull/197017) over 1 day, 226 additions and 14 deletions in 10 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[chunhtai](https://github.com/chunhtai)** &mdash; Adds redirect for listen package in api.flutter.dev<br />
  <sub>[#197068](https://github.com/flutter/flutter/pull/197068) merged on November 21, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/flutter/pull/197068) over 5 hours, 7 additions and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Justin McCandless](https://github.com/justinmc), [Loïc Sharma](https://github.com/loic-sharma)</sub><br />

</details>

## flutter/packages

### December 5, 2026 to December 11, 2026

31 commits.

* **[danielleon-cmd](https://github.com/danielleon-cmd)** &mdash; [material_ui] Hide the Android magnifier when dragging far from the line<br />
  <sub>[#13639](https://github.com/flutter/packages/pull/13639) merged on December 12, 2026 &mdash; **Large:** [25 comments](https://github.com/flutter/packages/pull/13639) over 4 weeks, 583 additions and 19 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Renzo Olivares](https://github.com/Renzo-Olivares)</sub><br />
  <sub><details><summary>6 images...</summary><img src="https://raw.githubusercontent.com/victogomez-cs/packages-fork/cf6eef78884786d3eeed393b1fec99d223453856/material_ui-magnifier-159230/before_1_on_text.png" width="360" alt="Before: touch on the text"><img src="https://raw.githubusercontent.com/victogomez-cs/packages-fork/cf6eef78884786d3eeed393b1fec99d223453856/material_ui-magnifier-159230/after_1_on_text.png" width="360" alt="After: touch on the text"><img src="https://raw.githubusercontent.com/victogomez-cs/packages-fork/cf6eef78884786d3eeed393b1fec99d223453856/material_ui-magnifier-159230/before_2_far_right.png" width="360" alt="Before: touch far right of the text"><img src="https://raw.githubusercontent.com/victogomez-cs/packages-fork/cf6eef78884786d3eeed393b1fec99d223453856/material_ui-magnifier-159230/after_2_far_right.png" width="360" alt="After: touch far right of the text"><img src="https://raw.githubusercontent.com/victogomez-cs/packages-fork/cf6eef78884786d3eeed393b1fec99d223453856/material_ui-magnifier-159230/before_3_back_on_text.png" width="360" alt="Before: touch back on the text"><img src="https://raw.githubusercontent.com/victogomez-cs/packages-fork/cf6eef78884786d3eeed393b1fec99d223453856/material_ui-magnifier-159230/after_3_back_on_text.png" width="360" alt="After: touch back on the text"></details></sub>

* **[Kostia Sokolovskyi](https://github.com/ksokolovskyi)** &mdash; [material_ui] Add Material 3 Expressive loading indicator<br />
  <sub>[#13429](https://github.com/flutter/packages/pull/13429) merged on December 9, 2026 &mdash; **Extra large:** [81 comments](https://github.com/flutter/packages/pull/13429) over 1 month, 2751 additions and 0 deletions in 18 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />

* **[Qun Cheng](https://github.com/QuncCccccc)** &mdash; [material_ui] Add Material 3 Expressive `TextButton`<br />
  <sub>[#13732](https://github.com/flutter/packages/pull/13732) merged on December 10, 2026 &mdash; **Large:** [12 comments](https://github.com/flutter/packages/pull/13732) over 2 weeks, 1392 additions and 81 deletions in 17 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Elliott Brooks](https://github.com/elliette)</sub><br />
  <sub><details><summary>1 image...</summary><img src="https://gist.githubusercontent.com/QuncCccccc/aba2243afce554b515eec724e62e5650/raw/13e3fb8cf9f752956ffd3392d4c27dc0022fc0f4/text_button_m3e.png" width="320" alt="Material 3 Expressive TextButton sizes, and disabled round and square buttons"></details></sub>

* **[Elliott Brooks](https://github.com/elliette)** &mdash; [material_ui] Implement `material2025` typography<br />
  <sub>[#13942](https://github.com/flutter/packages/pull/13942) merged on December 9, 2026 &mdash; **Extra large:** [4 comments](https://github.com/flutter/packages/pull/13942) over 1 day, 2810 additions and 61 deletions in 15 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />
  <sub><details><summary>1 image...</summary><img width="640" height="846" alt="material_expressive_typography_gif" src="https://github.com/user-attachments/assets/01617a2b-4eae-493d-aeee-1b5f3a5dd214" /></details></sub>

* **[Elliott Brooks](https://github.com/elliette)** &mdash; [material_ui] Add Material 3 Expressive `FloatingActionButton`<br />
  <sub>[#13823](https://github.com/flutter/packages/pull/13823) merged on December 9, 2026 &mdash; **Extra large:** [32 comments](https://github.com/flutter/packages/pull/13823) over 1 week, 1901 additions and 19 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />
  <sub><details><summary>1 image...</summary><img width="532" height="800" alt="fab_comparison" src="https://github.com/user-attachments/assets/a6729a6e-52fe-4354-93b6-d7f3cec1e1f3" /></details></sub>

* **[Qun Cheng](https://github.com/QuncCccccc)** &mdash; [material_ui] Add Material motion springs example<br />
  <sub>[#13539](https://github.com/flutter/packages/pull/13539) merged on December 10, 2026 &mdash; **Large:** [2 comments](https://github.com/flutter/packages/pull/13539) over 1 month, 680 additions and 0 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Elliott Brooks](https://github.com/elliette)</sub><br />
  <sub><details><summary>1 image...</summary><img src="https://gist.githubusercontent.com/QuncCccccc/7d319c2acd223f348186a929b78cf5d7/raw/fe6b70796be1e7bb166eb0ff309042bba97d816b/springs_example.gif" width="420" alt="Material 3 Expressive Springs example"></details></sub>

* **[Elliott Brooks](https://github.com/elliette)** &mdash; [tool][ci] Require override label for PRs with breaking changes in batch-release packages<br />
  <sub>[#13857](https://github.com/flutter/packages/pull/13857) merged on December 7, 2026 &mdash; **Medium:** [7 comments](https://github.com/flutter/packages/pull/13857) over 4 days, 445 additions and 31 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Tong Mu](https://github.com/dkwingsmt), [Kate Lovett](https://github.com/Piinks), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />
  <sub><details><summary>1 image...</summary><img width="471" height="118" alt="Screenshot 2026-12-02 at 12 32 50 PM" src="https://github.com/user-attachments/assets/0ab14eb4-8c0c-4c5c-be47-b5cfa4b4cd96" /></details></sub>

* **[Tong Mu](https://github.com/dkwingsmt)** &mdash; [material_ui] Migrate Slider and SliderTheme API doc snippets to {@example} (batch 13)<br />
  <sub>[#13723](https://github.com/flutter/packages/pull/13723) merged on December 10, 2026 &mdash; **Large:** [9 comments](https://github.com/flutter/packages/pull/13723) over 3 weeks, 450 additions and 128 deletions in 14 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />

* **[Yuichi Uchida Woody](https://github.com/yuichi0301)** &mdash; [google_sign_in_ios] Document App Check setup<br />
  <sub>[#13641](https://github.com/flutter/packages/pull/13641) merged on December 10, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/packages/pull/13641) over 3 weeks, 42 additions and 1 deletion in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken), [LongCatIsLooong](https://github.com/LongCatIsLooong)</sub><br />

* **[khb-works](https://github.com/khb-works)** &mdash; [in_app_purchase] Document base plans and offers on Android<br />
  <sub>[#13396](https://github.com/flutter/packages/pull/13396) merged on December 10, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/packages/pull/13396) over 1 month, 177 additions and 4 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks), [Peter Kammer](https://github.com/pjkammer)</sub><br />

* **[Prikshit](https://github.com/synchz)** &mdash; [go_router] Document creating GoRouter once instead of in build<br />
  <sub>[#13836](https://github.com/flutter/packages/pull/13836) merged on December 10, 2026 &mdash; **Small:** [18 comments](https://github.com/flutter/packages/pull/13836) over 1 week, 40 additions and 0 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Justin McCandless](https://github.com/justinmc), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[Edwin Hollen](https://github.com/edwin-hollen)** &mdash; [flutter_svg] Add golden widget tests for SVG filters<br />
  <sub>[#13658](https://github.com/flutter/packages/pull/13658) merged on December 11, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/packages/pull/13658) over 3 weeks, 190 additions and 4 deletions in 10 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [walley892](https://github.com/walley892), [gaaclarke](https://github.com/gaaclarke)</sub><br />

* **[Kate Lovett](https://github.com/Piinks)** &mdash; [two_dimensional_scrollables] Migrate to material_ui<br />
  <sub>[#13983](https://github.com/flutter/packages/pull/13983) merged on December 11, 2026 &mdash; **Small:** [26 comments](https://github.com/flutter/packages/pull/13983) over 20 hours, 100 additions and 103 deletions in 28 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mohellebi Abdessalem](https://github.com/AbdeMohlbi)</sub><br />

* **[Gray Mackall](https://github.com/gmackall)** &mdash; [various] Remove Artifact Hub Gradle repository scaffolding<br />
  <sub>[#13767](https://github.com/flutter/packages/pull/13767) merged on December 8, 2026 &mdash; **Large:** [5 comments](https://github.com/flutter/packages/pull/13767) over 2 weeks, 15 additions and 804 deletions in 93 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Reid Baker](https://github.com/reidbaker)</sub><br />

* **[Ibrar Ahmad](https://github.com/IbrarIlyas)** &mdash; [go_router] Fix path placement in GoRoute state restoration example<br />
  <sub>[#13875](https://github.com/flutter/packages/pull/13875) merged on December 11, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/packages/pull/13875) over 1 week, 4 additions and 1 deletion in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks), [Mohellebi Abdessalem](https://github.com/AbdeMohlbi)</sub><br />

* **[Navaron Bracke](https://github.com/navaronbracke)** &mdash; [material_ui] Dropdown button test refactor - part 1: dropdown_menu_item_test & dropdown_button_tester<br />
  <sub>[#13964](https://github.com/flutter/packages/pull/13964) merged on December 11, 2026 &mdash; **Large:** [12 comments](https://github.com/flutter/packages/pull/13964) over 2 days, 588 additions and 358 deletions in 4 files</sub><br />
  <sub>Reviewed by: [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[stuartmorgan](https://github.com/stuartmorgan)** &mdash; [tool] Fix repo tool changes being ignored by `analyze --no-dart`<br />
  <sub>[#13911](https://github.com/flutter/packages/pull/13911) merged on December 10, 2026 &mdash; **Medium:** [3 comments](https://github.com/flutter/packages/pull/13911) over 3 days, 270 additions and 47 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[mx-mobile](https://github.com/mx-mobile)** &mdash; [local_auth_android] remove orphaned resources<br />
  <sub>[#13860](https://github.com/flutter/packages/pull/13860) merged on December 8, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/packages/pull/13860) over 6 days, 5 additions and 21 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matt Boetger](https://github.com/mboetger), [Gray Mackall](https://github.com/gmackall)</sub><br />

* **[Mekala Mohankrishna](https://github.com/mmohankrishna-lab)** &mdash; [material_ui] Add a top inset to AlertDialog actions with nothing above them<br />
  <sub>[#13870](https://github.com/flutter/packages/pull/13870) merged on December 10, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/packages/pull/13870) over 1 week, 100 additions and 6 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[Loïc Sharma](https://github.com/loic-sharma)** &mdash; [local_auth, local_auth_darwin] Deprecate unused cancelButton APIs<br />
  <sub>[#13958](https://github.com/flutter/packages/pull/13958) merged on December 10, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/packages/pull/13958) over 1 day, 47 additions and 90 deletions in 14 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Chris Bracken](https://github.com/cbracken)</sub><br />

* **[Elliott Brooks](https://github.com/elliette)** &mdash; [material_ui] Share the `variantOf` lookup between widget themes for Expressive migration<br />
  <sub>[#13824](https://github.com/flutter/packages/pull/13824) merged on December 7, 2026 &mdash; **Medium:** [8 comments](https://github.com/flutter/packages/pull/13824) over 1 week, 227 additions and 79 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; [google_maps_flutter] Explicitly ignore errors from Dart callback tasks on iOS<br />
  <sub>[#13849](https://github.com/flutter/packages/pull/13849) merged on December 7, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/packages/pull/13849) over 5 days, 59 additions and 51 deletions in 25 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [stuartmorgan](https://github.com/stuartmorgan)</sub><br />

* **[jesswrd](https://github.com/jesswrd)** &mdash; [cross_file_android] Opt-in to newDsl and builtInKotlin<br />
  <sub>[#13960](https://github.com/flutter/packages/pull/13960) merged on December 10, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/packages/pull/13960) over 1 day, 4 additions and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Camille Simon](https://github.com/camsim99)</sub><br />

* **[jesswrd](https://github.com/jesswrd)** &mdash; [many] Enable built-in Kotlin and android.newDsl in remaining example apps<br />
  <sub>[#13961](https://github.com/flutter/packages/pull/13961) merged on December 10, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/packages/pull/13961) over 1 day, 4 additions and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Camille Simon](https://github.com/camsim99)</sub><br />

* **[stuartmorgan](https://github.com/stuartmorgan)** &mdash; [google_maps_flutter] Remove remaining references to `_objc` subtarget<br />
  <sub>[#13895](https://github.com/flutter/packages/pull/13895) merged on December 10, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/packages/pull/13895) over 6 days, 44 additions and 96 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LongCatIsLooong](https://github.com/LongCatIsLooong)</sub><br />

* **[Victoria Ashworth](https://github.com/vashworth)** &mdash; Redistribute iOS/macOS suggested reviewers<br />
  <sub>[#13889](https://github.com/flutter/packages/pull/13889) merged on December 10, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/packages/pull/13889) over 6 days, 10 additions and 10 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks), [LouiseHsu](https://github.com/LouiseHsu), [Elijah Okoroh](https://github.com/okorohelijah)</sub><br />

* **[Morgan :)](https://github.com/davidmorgan)** &mdash; [material_ui] Use URIs in the animated icons' part-of directives<br />
  <sub>[#13881](https://github.com/flutter/packages/pull/13881) merged on December 10, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/packages/pull/13881) over 6 days, 19 additions and 16 deletions in 17 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[jesswrd](https://github.com/jesswrd)** &mdash; [many] Opt-in to newDsl in Most Plugin Example Apps<br />
  <sub>[#13955](https://github.com/flutter/packages/pull/13955) merged on December 8, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/packages/pull/13955) over 1 hour, 42 additions and 42 deletions in 42 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Camille Simon](https://github.com/camsim99)</sub><br />

* **[Elliott Brooks](https://github.com/elliette)** &mdash; Revert "[material_ui] Implement M3E typography (#13476)"<br />
  <sub>[#13938](https://github.com/flutter/packages/pull/13938) merged on December 7, 2026 &mdash; **Extra large:** [2 comments](https://github.com/flutter/packages/pull/13938) over 1 hour, 74 additions and 2796 deletions in 18 files</sub><br />
  <sub>Reviewed by: [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[engine-flutter-autoroll](https://github.com/engine-flutter-autoroll)** &mdash; Roll Flutter (stable) from 7ba05ddf9b7a to 493b58a7f990 (11 revisions)<br />
  <sub>[#13988](https://github.com/flutter/packages/pull/13988) merged on December 11, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/packages/pull/13988) over 44 minutes, 1 addition and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [Flutter GitHub Bot](https://github.com/fluttergithubbot)</sub><br />

* **[Qun Cheng](https://github.com/QuncCccccc)** &mdash; Revert "[google_maps_flutter] Explicitly ignore errors from Dart callback tasks on iOS"<br />
  <sub>[#13937](https://github.com/flutter/packages/pull/13937) merged on December 7, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/packages/pull/13937) over 28 minutes, 51 additions and 59 deletions in 25 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jenn Magder](https://github.com/jmagman)</sub><br />

### November 28, 2026 to December 4, 2026

<details>
<summary>33 commits...</summary>

* **[Elliott Brooks](https://github.com/elliette)** &mdash; [material_ui] Implement M3E typography<br />
  <sub>[#13476](https://github.com/flutter/packages/pull/13476) merged on November 30, 2026 &mdash; **Extra large:** [20 comments](https://github.com/flutter/packages/pull/13476) over 1 month, 2796 additions and 74 deletions in 18 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />
  <sub><details><summary>1 image...</summary><img width="640" height="846" alt="material_expressive_typography_gif" src="https://github.com/user-attachments/assets/01617a2b-4eae-493d-aeee-1b5f3a5dd214" /></details></sub>

* **[muralikrishmt](https://github.com/muralikrishmt)** &mdash; [material_ui] Fix DropdownButtonFormField clipping the selected item's text<br />
  <sub>[#13827](https://github.com/flutter/packages/pull/13827) merged on December 4, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/packages/pull/13827) over 3 days, 153 additions and 2 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />
  <sub><details><summary>2 images...</summary><img width="800" alt="pr_136649_before" src="https://raw.githubusercontent.com/muralikrishmt/packages/pr-assets-136649/pr_136649_before.png" /><img width="800" alt="pr_136649_after" src="https://raw.githubusercontent.com/muralikrishmt/packages/pr-assets-136649/pr_136649_after.png" /></details></sub>

* **[Mekala Mohankrishna](https://github.com/mmohankrishna-lab)** &mdash; [material_ui] Fix RefreshIndicatorStatus.armed threshold on Android<br />
  <sub>[#13466](https://github.com/flutter/packages/pull/13466) merged on December 4, 2026 &mdash; **Medium:** [18 comments](https://github.com/flutter/packages/pull/13466) over 1 month, 304 additions and 17 deletions in 3 files</sub><br />
  <sub>Reviewed by: [Elliott Brooks](https://github.com/elliette), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[stuartmorgan](https://github.com/stuartmorgan)** &mdash; [google_maps_flutter] Add `_sdk11` iOS implementation variant<br />
  <sub>[#13591](https://github.com/flutter/packages/pull/13591) merged on December 3, 2026 &mdash; **Extra large:** [10 comments](https://github.com/flutter/packages/pull/13591) over 3 weeks, 28736 additions and 5 deletions in 135 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Victoria Ashworth](https://github.com/vashworth)</sub><br />

* **[Mekala Mohankrishna](https://github.com/mmohankrishna-lab)** &mdash; [material_ui] Respect PopScope when dragging or closing modal bottom sheets<br />
  <sub>[#13758](https://github.com/flutter/packages/pull/13758) merged on December 1, 2026 &mdash; **Large:** [9 comments](https://github.com/flutter/packages/pull/13758) over 1 week, 710 additions and 11 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Elliott Brooks](https://github.com/elliette)</sub><br />

* **[zhongliugo](https://github.com/flutter-zl)** &mdash; [material_ui] Add an opt-in keyboard focus ring for Material widgets<br />
  <sub>[#13508](https://github.com/flutter/packages/pull/13508) merged on December 2, 2026 &mdash; **Extra large:** [23 comments](https://github.com/flutter/packages/pull/13508) over 1 month, 1408 additions and 93 deletions in 18 files</sub><br />
  <sub>Reviewed by: [Qun Cheng](https://github.com/QuncCccccc), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar)</sub><br />

* **[stuartmorgan](https://github.com/stuartmorgan)** &mdash; [google_maps_flutter] Make the `_sdk9` package the iOS default<br />
  <sub>[#13587](https://github.com/flutter/packages/pull/13587) merged on November 30, 2026 &mdash; **Extra large:** [2 comments](https://github.com/flutter/packages/pull/13587) over 3 weeks, 35 additions and 31915 deletions in 163 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [hellohuanlin](https://github.com/hellohuanlin)</sub><br />

* **[Mekala Mohankrishna](https://github.com/mmohankrishna-lab)** &mdash; [material_ui] Prevent overlay content scrolls from changing AppBar scrolled-under color<br />
  <sub>[#13594](https://github.com/flutter/packages/pull/13594) merged on December 4, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/packages/pull/13594) over 3 weeks, 188 additions and 1 deletion in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[stuartmorgan](https://github.com/stuartmorgan)** &mdash; [tool] Include Swift in warning-as-error modes<br />
  <sub>[#13284](https://github.com/flutter/packages/pull/13284) merged on December 1, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/packages/pull/13284) over 1 month, 24 additions and 3 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jenn Magder](https://github.com/jmagman)</sub><br />

* **[muralikrishmt](https://github.com/muralikrishmt)** &mdash; [material_ui] Update MenuAnchor.childFocusNode docs to match current focus behavior<br />
  <sub>[#13703](https://github.com/flutter/packages/pull/13703) merged on December 4, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/packages/pull/13703) over 2 weeks, 11 additions and 5 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[ANUJ KUMAR](https://github.com/shivanuj13)** &mdash; [material_ui] OutlineInputBorder: Fix label animation and gap rendering<br />
  <sub>[#13317](https://github.com/flutter/packages/pull/13317) merged on December 3, 2026 &mdash; **Small:** [19 comments](https://github.com/flutter/packages/pull/13317) over 1 month, 135 additions and 24 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Tong Mu](https://github.com/dkwingsmt), [Elliott Brooks](https://github.com/elliette)</sub><br />

* **[Camille Simon](https://github.com/camsim99)** &mdash; [camera_android_camerax] Fix preview rotation when stream sharing<br />
  <sub>[#13474](https://github.com/flutter/packages/pull/13474) merged on December 2, 2026 &mdash; **Extra large:** [10 comments](https://github.com/flutter/packages/pull/13474) over 1 month, 3385 additions and 705 deletions in 23 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matt Boetger](https://github.com/mboetger)</sub><br />

* **[Maxime Rougieux](https://github.com/MaximeRougieux)** &mdash; [go_router_builder] Support nested parentheses, groups, and lookaround assertions in path parameters<br />
  <sub>[#12764](https://github.com/flutter/packages/pull/12764) merged on December 2, 2026 &mdash; **Small:** [16 comments](https://github.com/flutter/packages/pull/12764) over 2 months, 176 additions and 16 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks), [Elliott Brooks](https://github.com/elliette)</sub><br />

* **[Victoria Ashworth](https://github.com/vashworth)** &mdash; [image_picker_ios] Fix test failure on Xcode 27.2<br />
  <sub>[#13779](https://github.com/flutter/packages/pull/13779) merged on December 1, 2026 &mdash; **Small:** [19 comments](https://github.com/flutter/packages/pull/13779) over 6 days, 64 additions and 56 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jenn Magder](https://github.com/jmagman)</sub><br />

* **[Mekala Mohankrishna](https://github.com/mmohankrishna-lab)** &mdash; [material_ui] Document TableRowInkWell ink being hidden by TableRow.d…<br />
  <sub>[#13550](https://github.com/flutter/packages/pull/13550) merged on December 4, 2026 &mdash; **Small:** [16 comments](https://github.com/flutter/packages/pull/13550) over 4 weeks, 30 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[zhongliugo](https://github.com/flutter-zl)** &mdash; [material_ui] Revert the opt-in keyboard focus ring (#13508)<br />
  <sub>[#13859](https://github.com/flutter/packages/pull/13859) merged on December 2, 2026 &mdash; **Extra large:** [2 comments](https://github.com/flutter/packages/pull/13859) over 3 hours, 93 additions and 1408 deletions in 18 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Mouad Debbar](https://github.com/mdebbar), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />

* **[Victoria Ashworth](https://github.com/vashworth)** &mdash; Upgrade CI to Xcode 27.2<br />
  <sub>[#13707](https://github.com/flutter/packages/pull/13707) merged on December 2, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/packages/pull/13707) over 2 weeks, 8 additions and 8 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [LongCatIsLooong](https://github.com/LongCatIsLooong)</sub><br />

* **[David Miguel Lozano](https://github.com/davidmigloz)** &mdash; [go_router] Fix onException recovery with onEnter<br />
  <sub>[#12216](https://github.com/flutter/packages/pull/12216) merged on December 1, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/packages/pull/12216) over 4 months, 216 additions and 3 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks), [Mohellebi Abdessalem](https://github.com/AbdeMohlbi)</sub><br />

* **[HVitureira](https://github.com/HVitureira)** &mdash; [go_router] Forward notifyRootObserver through StatefulShellRouteData.$route<br />
  <sub>[#13323](https://github.com/flutter/packages/pull/13323) merged on November 30, 2026 &mdash; **Small:** [13 comments](https://github.com/flutter/packages/pull/13323) over 1 month, 135 additions and 0 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks), [chunhtai](https://github.com/chunhtai)</sub><br />

* **[muralikrishmt](https://github.com/muralikrishmt)** &mdash; [material_ui] Fix DropdownButton menu not repositioning on window resize<br />
  <sub>[#13632](https://github.com/flutter/packages/pull/13632) merged on December 4, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/packages/pull/13632) over 3 weeks, 109 additions and 9 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks)</sub><br />

* **[Koji Wakamiya](https://github.com/koji-1009)** &mdash; [cupertino_ui] Fix paintsChild for hidden CupertinoTextSelectionToolbar items<br />
  <sub>[#13694](https://github.com/flutter/packages/pull/13694) merged on December 4, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/packages/pull/13694) over 2 weeks, 41 additions and 0 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Tong Mu](https://github.com/dkwingsmt), [Peter Kammer](https://github.com/pjkammer)</sub><br />

* **[ftsui](https://github.com/ftsui)** &mdash; [url_launcher_windows] Trim unescaped file URLs at the null terminator<br />
  <sub>[#13733](https://github.com/flutter/packages/pull/13733) merged on December 3, 2026 &mdash; **Small:** [13 comments](https://github.com/flutter/packages/pull/13733) over 1 week, 50 additions and 7 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Loïc Sharma](https://github.com/loic-sharma), [Matthew Kosarek](https://github.com/mattkae)</sub><br />

* **[Victor Sanni](https://github.com/victorsanni)** &mdash; [cupertino_ui] Document CupertinoTabScaffold background color behind bottom view insets<br />
  <sub>[#13620](https://github.com/flutter/packages/pull/13620) merged on December 2, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/packages/pull/13620) over 3 weeks, 71 additions and 0 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Tong Mu](https://github.com/dkwingsmt)</sub><br />

* **[SaiTatter](https://github.com/saitatter)** &mdash; [vector_graphics_compiler] Accept an empty self-closing defs element<br />
  <sub>[#13665](https://github.com/flutter/packages/pull/13665) merged on November 30, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/packages/pull/13665) over 2 weeks, 20 additions and 2 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [zxdan](https://github.com/zxdan-git)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; [video_player_avfoundation] Fix CoreVideoDisplayLink deprecation warning<br />
  <sub>[#13846](https://github.com/flutter/packages/pull/13846) merged on December 3, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/packages/pull/13846) over 1 day, 9 additions and 4 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Victoria Ashworth](https://github.com/vashworth), [stuartmorgan](https://github.com/stuartmorgan)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; [tool] Apply diff-based exemptions in update-release-info minimal mode<br />
  <sub>[#13782](https://github.com/flutter/packages/pull/13782) merged on November 30, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/packages/pull/13782) over 5 days, 84 additions and 32 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [stuartmorgan](https://github.com/stuartmorgan)</sub><br />

* **[Mouad Debbar](https://github.com/mdebbar)** &mdash; [google_maps_flutter_web] Wait for map div layout before triggering idle in test<br />
  <sub>[#13893](https://github.com/flutter/packages/pull/13893) merged on December 4, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/packages/pull/13893) over 2 hours, 33 additions and 2 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Harry Terkelsen](https://github.com/harryterkelsen)</sub><br />

* **[Qun Cheng](https://github.com/QuncCccccc)** &mdash; [material_ui] Simplify the wording of the `ElevatedButton`, `FilledButton`, and `OutlinedButton` defaults docs<br />
  <sub>[#13791](https://github.com/flutter/packages/pull/13791) merged on December 1, 2026 &mdash; **Small:** [10 comments](https://github.com/flutter/packages/pull/13791) over 6 days, 34 additions and 26 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Elliott Brooks](https://github.com/elliette)</sub><br />

* **[LouiseHsu](https://github.com/LouiseHsu)** &mdash; [two_dimensional_scrollables] Resolve viewport-relative scrollCacheExtent into pixels<br />
  <sub>[#13843](https://github.com/flutter/packages/pull/13843) merged on December 1, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/packages/pull/13843) over 1 hour, 122 additions and 7 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Matt Boetger](https://github.com/mboetger), [Kate Lovett](https://github.com/Piinks), [chunhtai](https://github.com/chunhtai)</sub><br />

* **[Brandon DeRosier](https://github.com/bdero)** &mdash; [vector_graphics] Fix pattern shader leaking onto shapes with the same paint<br />
  <sub>[#13807](https://github.com/flutter/packages/pull/13807) merged on December 1, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/packages/pull/13807) over 19 hours, 86 additions and 3 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [walley892](https://github.com/walley892)</sub><br />

* **[Mairramer](https://github.com/Mairramer)** &mdash; [camera_android_camerax] Remove ImageFormatGroup.values usage in test<br />
  <sub>[#13787](https://github.com/flutter/packages/pull/13787) merged on November 30, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/packages/pull/13787) over 5 days, 8 additions and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Camille Simon](https://github.com/camsim99)</sub><br />

* **[engine-flutter-autoroll](https://github.com/engine-flutter-autoroll)** &mdash; Roll Flutter (stable) from ae9b586f34a8 to 7ba05ddf9b7a (11 revisions)<br />
  <sub>[#13903](https://github.com/flutter/packages/pull/13903) merged on December 5, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/packages/pull/13903) over 45 minutes, 1 addition and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [Flutter GitHub Bot](https://github.com/fluttergithubbot)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; Revert "[tool] Include Swift in warning-as-error modes"<br />
  <sub>[#13845](https://github.com/flutter/packages/pull/13845) merged on December 2, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/packages/pull/13845) over 41 minutes, 3 additions and 24 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Victoria Ashworth](https://github.com/vashworth)</sub><br />

</details>

### November 21, 2026 to November 27, 2026

<details>
<summary>12 commits...</summary>

* **[stuartmorgan](https://github.com/stuartmorgan)** &mdash; [video_player] Convert remaining code to Swift<br />
  <sub>[#13643](https://github.com/flutter/packages/pull/13643) merged on November 24, 2026 &mdash; **Large:** [47 comments](https://github.com/flutter/packages/pull/13643) over 1 week, 448 additions and 602 deletions in 33 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jenn Magder](https://github.com/jmagman), [LongCatIsLooong](https://github.com/LongCatIsLooong)</sub><br />

* **[SaiTatter](https://github.com/saitatter)** &mdash; [vector_graphics_compiler] Scale the initial stroke width<br />
  <sub>[#13577](https://github.com/flutter/packages/pull/13577) merged on November 23, 2026 &mdash; **Small:** [25 comments](https://github.com/flutter/packages/pull/13577) over 2 weeks, 72 additions and 13 deletions in 7 files</sub><br />
  <sub>Reviewed by: [Jim Graham](https://github.com/flar), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Andy Wolff](https://github.com/andywolff), [gaaclarke](https://github.com/gaaclarke)</sub><br />
  <sub><details><summary>1 image...</summary>![Comparison of main, this PR and Chrome](https://raw.githubusercontent.com/saitatter/packages/pr-assets/default-stroke-pr.png)</details></sub>

* **[Qun Cheng](https://github.com/QuncCccccc)** &mdash; [material_ui] Add Material 3 Expressive `OutlinedButton`<br />
  <sub>[#13724](https://github.com/flutter/packages/pull/13724) merged on November 25, 2026 &mdash; **Large:** [6 comments](https://github.com/flutter/packages/pull/13724) over 6 days, 1456 additions and 12 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Elliott Brooks](https://github.com/elliette)</sub><br />
  <sub><details><summary>1 image...</summary><img src="https://gist.githubusercontent.com/QuncCccccc/aba2243afce554b515eec724e62e5650/raw/13e3fb8cf9f752956ffd3392d4c27dc0022fc0f4/outlined_button_m3e.png" width="320" alt="Material 3 Expressive OutlinedButton sizes, shapes, toggle buttons, and disabled buttons"></details></sub>

* **[Qun Cheng](https://github.com/QuncCccccc)** &mdash; [material_ui] Add Material 3 Expressive `FilledButton` and Filled Tonal button (`FilledButton.tonal`)<br />
  <sub>[#13702](https://github.com/flutter/packages/pull/13702) merged on November 24, 2026 &mdash; **Extra large:** [10 comments](https://github.com/flutter/packages/pull/13702) over 6 days, 1907 additions and 12 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Elliott Brooks](https://github.com/elliette)</sub><br />
  <sub><details><summary>2 images...</summary><img src="https://gist.githubusercontent.com/QuncCccccc/aba2243afce554b515eec724e62e5650/raw/1fdcb34d37b2e1740b3e9a3e5eabc5f307b9e595/filled_button_m3e.png" width="320" alt="Material 3 Expressive FilledButton sizes, shapes, toggle buttons, and disabled buttons"><img src="https://gist.githubusercontent.com/QuncCccccc/aba2243afce554b515eec724e62e5650/raw/1fdcb34d37b2e1740b3e9a3e5eabc5f307b9e595/filled_tonal_button_m3e.png" width="320" alt="Material 3 Expressive FilledButton.tonal sizes, shapes, toggle buttons, and disabled buttons"></details></sub>

* **[Jenn Magder](https://github.com/jmagman)** &mdash; [in_app_purchase_storekit] Suppress StoreKit 1 deprecations in imported headers<br />
  <sub>[#13745](https://github.com/flutter/packages/pull/13745) merged on November 23, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/packages/pull/13745) over 2 days, 31 additions and 0 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [stuartmorgan](https://github.com/stuartmorgan)</sub><br />

* **[Tong Mu](https://github.com/dkwingsmt)** &mdash; [material_ui] Migrate RangeSlider API doc snippets to {@example} (batch 14)<br />
  <sub>[#13725](https://github.com/flutter/packages/pull/13725) merged on November 24, 2026 &mdash; **Medium:** [7 comments](https://github.com/flutter/packages/pull/13725) over 5 days, 320 additions and 69 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />

* **[Tong Mu](https://github.com/dkwingsmt)** &mdash; [material_ui] Migrate Chip and ChipTheme API doc snippets to {@example} (batch 11)<br />
  <sub>[#13720](https://github.com/flutter/packages/pull/13720) merged on November 23, 2026 &mdash; **Medium:** [2 comments](https://github.com/flutter/packages/pull/13720) over 4 days, 317 additions and 110 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />

* **[Tong Mu](https://github.com/dkwingsmt)** &mdash; [material_ui] Migrate Dialog, AlertDialog, and SimpleDialog API doc snippets to {@example} (batch 12)<br />
  <sub>[#13721](https://github.com/flutter/packages/pull/13721) merged on November 23, 2026 &mdash; **Large:** [8 comments](https://github.com/flutter/packages/pull/13721) over 4 days, 436 additions and 97 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Qun Cheng](https://github.com/QuncCccccc)</sub><br />

* **[palmoni5](https://github.com/palmoni5)** &mdash; [flutter_svg] Correct the default clip diagnostic value<br />
  <sub>[#13600](https://github.com/flutter/packages/pull/13600) merged on November 25, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/packages/pull/13600) over 2 weeks, 23 additions and 2 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [zxdan](https://github.com/zxdan-git)</sub><br />

* **[Jenn Magder](https://github.com/jmagman)** &mdash; [tool] Exempt Kotlin DSL Gradle files like their Groovy equivalents<br />
  <sub>[#13780](https://github.com/flutter/packages/pull/13780) merged on November 25, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/packages/pull/13780) over 52 minutes, 60 additions and 1 deletion in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [stuartmorgan](https://github.com/stuartmorgan)</sub><br />

* **[Qun Cheng](https://github.com/QuncCccccc)** &mdash; [material_ui] Fix doc errors in the `OutlinedButton` and `TextButton`<br />
  <sub>[#13739](https://github.com/flutter/packages/pull/13739) merged on November 25, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/packages/pull/13739) over 4 days, 49 additions and 34 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Elliott Brooks](https://github.com/elliette)</sub><br />

* **[Victoria Ashworth](https://github.com/vashworth)** &mdash; [in_app_purchase_storekit] Fix test failure on Xcode 27.2<br />
  <sub>[#13778](https://github.com/flutter/packages/pull/13778) merged on November 24, 2026 &mdash; **Small:** [1 comment](https://github.com/flutter/packages/pull/13778) over 1 hour, 15 additions and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jenn Magder](https://github.com/jmagman)</sub><br />

</details>

### November 14, 2026 to November 20, 2026

<details>
<summary>2 commits...</summary>

* **[BHAGYA PRASAD](https://github.com/Bhagyaprasad92)** &mdash; [cupertino_ui] Adopt code excerpts in README<br />
  <sub>[#13400](https://github.com/flutter/packages/pull/13400) merged on November 22, 2026 &mdash; **Small:** [26 comments](https://github.com/flutter/packages/pull/13400) over 4 weeks, 141 additions and 6 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Tong Mu](https://github.com/dkwingsmt), [Peter Kammer](https://github.com/pjkammer)</sub><br />

* **[LouiseHsu](https://github.com/LouiseHsu)** &mdash; [material_ui] Make tests independent of the default scroll cache extent<br />
  <sub>[#13715](https://github.com/flutter/packages/pull/13715) merged on November 21, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/packages/pull/13715) over 2 days, 108 additions and 74 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [chunhtai](https://github.com/chunhtai)</sub><br />

</details>

## flutter/website

### December 5, 2026 to December 11, 2026

39 commits.

* **[Reid-Agent](https://github.com/reidbaker-agent)** &mdash; [Android] Add Flutter 3.50 breaking-change page for the Flutter Gradle Plugin Variant API migration<br />
  <sub>[#14053](https://github.com/flutter/website/pull/14053) merged on December 7, 2026 &mdash; **Large:** [85 comments](https://github.com/flutter/website/pull/14053) over 3 weeks, 599 additions and 6 deletions in 3 files</sub><br />
  <sub>Reviewed by: [Matt Boetger](https://github.com/mboetger), [Reid Baker](https://github.com/reidbaker), [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kevin Lamenzo](https://github.com/lamek), [Gray Mackall](https://github.com/gmackall)</sub><br />

* **[Jess K](https://github.com/jesskuras)** &mdash; Remove gen-l10n header workaround after Flutter 3.50.2<br />
  <sub>[#14195](https://github.com/flutter/website/pull/14195) merged on December 10, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/website/pull/14195) over 5 hours, 39 additions and 80 deletions in 10 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kevin Lamenzo](https://github.com/lamek), [Ben Konyi](https://github.com/bkonyi)</sub><br />

* **[Kilian Schulte](https://github.com/schultek)** &mdash; Use static const IconData on MaterialSymbols for tree-shaking<br />
  <sub>[#14151](https://github.com/flutter/website/pull/14151) merged on December 7, 2026 &mdash; **Extra large:** [11 comments](https://github.com/flutter/website/pull/14151) over 5 days, 14297 additions and 12738 deletions in 64 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[Mohammed Al-Samarraie](https://github.com/mohamedalsamrai)** &mdash; Use named uniforms instead of setFloat on the fragment shaders page<br />
  <sub>[#14017](https://github.com/flutter/website/pull/14017) merged on December 8, 2026 &mdash; **Small:** [11 comments](https://github.com/flutter/website/pull/14017) over 1 month, 35 additions and 25 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [gaaclarke](https://github.com/gaaclarke), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; Land Flutter Bench<br />
  <sub>[#14199](https://github.com/flutter/website/pull/14199) merged on December 10, 2026 &mdash; **Extra large:** [7 comments](https://github.com/flutter/website/pull/14199) over 19 hours, 24065 additions and 5655 deletions in 21 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; Flutter Bench design, mobile, chart, and sorting updates<br />
  <sub>[#14197](https://github.com/flutter/website/pull/14197) merged on December 10, 2026 &mdash; **Extra large:** [3 comments](https://github.com/flutter/website/pull/14197) over 3 hours, 3020 additions and 673 deletions in 51 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; Add FlutterBench methodology components<br />
  <sub>[#14187](https://github.com/flutter/website/pull/14187) merged on December 8, 2026 &mdash; **Large:** [6 comments](https://github.com/flutter/website/pull/14187) over 1 hour, 1122 additions and 0 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; FlutterBench long-form page components<br />
  <sub>[#14184](https://github.com/flutter/website/pull/14184) merged on December 8, 2026 &mdash; **Large:** [8 comments](https://github.com/flutter/website/pull/14184) over 57 minutes, 694 additions and 0 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; FlutterBench row detail drawer<br />
  <sub>[#14172](https://github.com/flutter/website/pull/14172) merged on December 8, 2026 &mdash; **Large:** [8 comments](https://github.com/flutter/website/pull/14172) over 4 days, 869 additions and 25 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; FlutterBench leaderboard table component<br />
  <sub>[#14170](https://github.com/flutter/website/pull/14170) merged on December 8, 2026 &mdash; **Large:** [8 comments](https://github.com/flutter/website/pull/14170) over 4 days, 517 additions and 7 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; FlutterBench page shell<br />
  <sub>[#14169](https://github.com/flutter/website/pull/14169) merged on December 8, 2026 &mdash; **Medium:** [4 comments](https://github.com/flutter/website/pull/14169) over 4 days, 328 additions and 0 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; FlutterBench results model and placeholder data<br />
  <sub>[#14168](https://github.com/flutter/website/pull/14168) merged on December 8, 2026 &mdash; **Extra large:** [9 comments](https://github.com/flutter/website/pull/14168) over 4 days, 6752 additions and 0 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Jess K](https://github.com/jesskuras)** &mdash; Add 'Persist data with Cloud Firestore' cookbook recipe<br />
  <sub>[#14127](https://github.com/flutter/website/pull/14127) merged on December 7, 2026 &mdash; **Large:** [6 comments](https://github.com/flutter/website/pull/14127) over 2 weeks, 845 additions and 4 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Kilian Schulte](https://github.com/schultek)** &mdash; [site_shared] Extract docs navigation, PageHeader, TrailingContent, and PageSourceInfo<br />
  <sub>[#14208](https://github.com/flutter/website/pull/14208) merged on December 11, 2026 &mdash; **Large:** [3 comments](https://github.com/flutter/website/pull/14208) over 8 hours, 564 additions and 194 deletions in 17 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Kilian Schulte](https://github.com/schultek)** &mdash; [site_shared] Unify banner format and share BannerContent across sites<br />
  <sub>[#14193](https://github.com/flutter/website/pull/14193) merged on December 10, 2026 &mdash; **Large:** [4 comments](https://github.com/flutter/website/pull/14193) over 15 hours, 158 additions and 364 deletions in 12 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Kilian Schulte](https://github.com/schultek)** &mdash; [site_shared] Extract templating, markdown output, glossary, and docs extensions<br />
  <sub>[#14202](https://github.com/flutter/website/pull/14202) merged on December 11, 2026 &mdash; **Large:** [7 comments](https://github.com/flutter/website/pull/14202) over 1 day, 747 additions and 447 deletions in 27 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; Pin jaspr packages to 0.24.0-beta.2 to fix CI analysis<br />
  <sub>[#14206](https://github.com/flutter/website/pull/14206) merged on December 10, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14206) over 13 minutes, 10 additions and 10 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Michael Thomsen](https://github.com/mit-mit)** &mdash; Remove stale research signup links<br />
  <sub>[#14181](https://github.com/flutter/website/pull/14181) merged on December 9, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/website/pull/14181) over 1 day, 6 additions and 18 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; Add the FlutterBench hero banner<br />
  <sub>[#14186](https://github.com/flutter/website/pull/14186) merged on December 8, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14186) over 1 hour, 168 additions and 20 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; Add the FlutterBench Dataset page<br />
  <sub>[#14185](https://github.com/flutter/website/pull/14185) merged on December 8, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/website/pull/14185) over 57 minutes, 57 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; FlutterBench leaderboard filters<br />
  <sub>[#14171](https://github.com/flutter/website/pull/14171) merged on December 8, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14171) over 4 days, 224 additions and 4 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; Docs CUJ index: FlutterBench coverage support<br />
  <sub>[#14167](https://github.com/flutter/website/pull/14167) merged on December 8, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/website/pull/14167) over 4 days, 132 additions and 14 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Abdallah Shaban](https://github.com/abdallahshaban557)** &mdash; Add MediaPipe link to docs.flutter.dev AI sidebar<br />
  <sub>[#14214](https://github.com/flutter/website/pull/14214) merged on December 11, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/website/pull/14214) over 1 hour, 3 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[marwan2585](https://github.com/marwan2585)** &mdash; docs: explain navigation terms before routing examples<br />
  <sub>[#14207](https://github.com/flutter/website/pull/14207) merged on December 11, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/website/pull/14207) over 22 hours, 21 additions and 8 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Jess K](https://github.com/jesskuras)** &mdash; Add Claude Marketplace install instructions for the Dart and Flutter plugin<br />
  <sub>[#14145](https://github.com/flutter/website/pull/14145) merged on December 8, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14145) over 1 week, 20 additions and 10 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Keerti Parthasarathy](https://github.com/keertip), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[John Ryan](https://github.com/johnpryan)** &mdash; Add DevTools 2.63.0 release notes<br />
  <sub>[#14178](https://github.com/flutter/website/pull/14178) merged on December 8, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/website/pull/14178) over 20 hours, 102 additions and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Jess K](https://github.com/jesskuras)** &mdash; Link Firebase guide, Firestore recipe, and agent skills from related pages<br />
  <sub>[#14196](https://github.com/flutter/website/pull/14196) merged on December 9, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/website/pull/14196) over 4 hours, 39 additions and 0 deletions in 5 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[marwan2585](https://github.com/marwan2585)** &mdash; docs: clarify adaptive launcher icons for Android flavors<br />
  <sub>[#14183](https://github.com/flutter/website/pull/14183) merged on December 9, 2026 &mdash; **Small:** [7 comments](https://github.com/flutter/website/pull/14183) over 23 hours, 11 additions and 0 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Kilian Schulte](https://github.com/schultek)** &mdash; [site_shared] Support post image fallback in blog cards and update blog links<br />
  <sub>[#14194](https://github.com/flutter/website/pull/14194) merged on December 9, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14194) over 41 minutes, 12 additions and 5 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Abdelrahman Essam](https://github.com/Abdelrahmanessam1254)** &mdash; Add images for six Cupertino widget catalog entries<br />
  <sub>[#14192](https://github.com/flutter/website/pull/14192) merged on December 9, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14192) over 6 hours, 12 additions and 0 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Jess K](https://github.com/jesskuras)** &mdash; Fix missing const removal and imports in the tutorial<br />
  <sub>[#14189](https://github.com/flutter/website/pull/14189) merged on December 8, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/website/pull/14189) over 15 minutes, 27 additions and 2 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[Ahmad-Rasidi](https://github.com/rasidi3112)** &mdash; Fix three broken links in flutter.dev blog posts<br />
  <sub>[#14176](https://github.com/flutter/website/pull/14176) merged on December 8, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/website/pull/14176) over 1 day, 3 additions and 3 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[송준선 (Evan Song)](https://github.com/Evvvaaaaan)** &mdash; Update gen-l10n options table for removed synthetic package<br />
  <sub>[#14174](https://github.com/flutter/website/pull/14174) merged on December 8, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/website/pull/14174) over 3 days, 3 additions and 3 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Kilian Schulte](https://github.com/schultek)** &mdash; [site_shared] Remove site-specific key parameters from TutorialNavigationExtension<br />
  <sub>[#14203](https://github.com/flutter/website/pull/14203) merged on December 11, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/website/pull/14203) over 1 day, 2 additions and 14 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[marwan2585](https://github.com/marwan2585)** &mdash; docs: explain adaptive Material page transitions<br />
  <sub>[#14200](https://github.com/flutter/website/pull/14200) merged on December 11, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/website/pull/14200) over 1 day, 6 additions and 5 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[marwan2585](https://github.com/marwan2585)** &mdash; docs: clarify how to measure GenUI prompt size<br />
  <sub>[#14201](https://github.com/flutter/website/pull/14201) merged on December 10, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/website/pull/14201) over 19 hours, 5 additions and 3 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Abdallah Shaban](https://github.com/abdallahshaban557)** &mdash; Add MediaPipe Tasks for Flutter to flutter.dev/ai<br />
  <sub>[#14205](https://github.com/flutter/website/pull/14205) merged on December 10, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14205) over 5 hours, 100 additions and 1 deletion in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[Abdelrahman Essam](https://github.com/Abdelrahmanessam1254)** &mdash; Fix module creation path in legacy iOS add-to-app setup<br />
  <sub>[#14175](https://github.com/flutter/website/pull/14175) merged on December 7, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/website/pull/14175) over 1 day, 1 addition and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Jess K](https://github.com/jesskuras)** &mdash; Document bridge limitations and unmigrated apps in material_ui migration guide<br />
  <sub>[#14148](https://github.com/flutter/website/pull/14148) merged on December 10, 2026 &mdash; **Small:** [9 comments](https://github.com/flutter/website/pull/14148) over 1 week, 136 additions and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Kate Lovett](https://github.com/Piinks), [Connie Ooi ](https://github.com/conooi)</sub><br />

### November 28, 2026 to December 4, 2026

<details>
<summary>16 commits...</summary>

* **[Kilian Schulte](https://github.com/schultek)** &mdash; Replace Material Symbols icon font with inline SVGs<br />
  <sub>[#14150](https://github.com/flutter/website/pull/14150) merged on December 6, 2026 &mdash; **Extra large:** [30 comments](https://github.com/flutter/website/pull/14150) over 5 days, 13287 additions and 484 deletions in 92 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Abdallah Shaban](https://github.com/abdallahshaban557), [Parker Lougheed](https://github.com/parlough), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[Reid-Agent](https://github.com/reidbaker-agent)** &mdash; [Android] Add Flutter 3.50 breaking-change page for minimum build tool versions<br />
  <sub>[#14090](https://github.com/flutter/website/pull/14090) merged on December 1, 2026 &mdash; **Medium:** [31 comments](https://github.com/flutter/website/pull/14090) over 2 weeks, 329 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [jesswrd](https://github.com/jesswrd), [Reid Baker](https://github.com/reidbaker), [Kevin Lamenzo](https://github.com/lamek)</sub><br />

* **[Jess K](https://github.com/jesskuras)** &mdash; Share writing and code agent skills in a site_skills package<br />
  <sub>[#14132](https://github.com/flutter/website/pull/14132) merged on December 4, 2026 &mdash; **Extra large:** [12 comments](https://github.com/flutter/website/pull/14132) over 1 week, 6072 additions and 42 deletions in 56 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Kilian Schulte](https://github.com/schultek)** &mdash; [dash_site] Combine staged site previews into a single PR comment with status indicators<br />
  <sub>[#14137](https://github.com/flutter/website/pull/14137) merged on December 3, 2026 &mdash; **Large:** [13 comments](https://github.com/flutter/website/pull/14137) over 6 days, 543 additions and 79 deletions in 3 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Parker Lougheed](https://github.com/parlough)** &mdash; Consolidate old www site-specific docs and agent skills<br />
  <sub>[#14159](https://github.com/flutter/website/pull/14159) merged on December 1, 2026 &mdash; **Large:** [8 comments](https://github.com/flutter/website/pull/14159) over 44 minutes, 208 additions and 502 deletions in 13 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[Abdallah Shaban](https://github.com/abdallahshaban557)** &mdash; feat: Add Champslig case study to showcase section<br />
  <sub>[#14160](https://github.com/flutter/website/pull/14160) merged on December 1, 2026 &mdash; **Small:** [23 comments](https://github.com/flutter/website/pull/14160) over 47 minutes, 207 additions and 0 deletions in 6 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[Parker Lougheed](https://github.com/parlough)** &mdash; Use stable 3.14 SDK constraints and versions<br />
  <sub>[#14157](https://github.com/flutter/website/pull/14157) merged on December 1, 2026 &mdash; **Medium:** [13 comments](https://github.com/flutter/website/pull/14157) over 5 hours, 197 additions and 199 deletions in 163 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; Clarify Safari COEP and multi-threaded Wasm GPU workloads<br />
  <sub>[#14118](https://github.com/flutter/website/pull/14118) merged on November 30, 2026 &mdash; **Small:** [13 comments](https://github.com/flutter/website/pull/14118) over 1 week, 37 additions and 5 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[Carlos Mendonça](https://github.com/CarlosMendonca)** &mdash; Add blog post: Beyond the six screens<br />
  <sub>[#14133](https://github.com/flutter/website/pull/14133) merged on November 30, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/website/pull/14133) over 4 days, 138 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[Sumit kumar](https://github.com/sumit-2007-git)** &mdash; Fix inline code spacing, unclosed backticks, and stale anchor refs<br />
  <sub>[#14074](https://github.com/flutter/website/pull/14074) merged on November 30, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/website/pull/14074) over 2 weeks, 16 additions and 17 deletions in 14 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Sumit kumar](https://github.com/sumit-2007-git)** &mdash; docs: fix broken callout, unclosed backticks, and spacing typos<br />
  <sub>[#14069](https://github.com/flutter/website/pull/14069) merged on November 30, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/website/pull/14069) over 2 weeks, 12 additions and 12 deletions in 9 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; Enable :::note alerts on flutter.dev<br />
  <sub>[#14166](https://github.com/flutter/website/pull/14166) merged on December 6, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14166) over 2 days, 22 additions and 4 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Eric Windmill](https://github.com/ericwindmill)** &mdash; Remove survey link from FWE page<br />
  <sub>[#14146](https://github.com/flutter/website/pull/14146) merged on November 30, 2026 &mdash; **Small:** [2 comments](https://github.com/flutter/website/pull/14146) over 1 hour, 0 additions and 14 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[Jess K](https://github.com/jesskuras)** &mdash; Update Antigravity plugin install steps for the Plugin Marketplace<br />
  <sub>[#14163](https://github.com/flutter/website/pull/14163) merged on December 4, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14163) over 2 days, 43 additions and 31 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[jesswrd](https://github.com/jesswrd)** &mdash; [Android] Clarify when the Flutter tool adds Gradle Properties<br />
  <sub>[#14134](https://github.com/flutter/website/pull/14134) merged on November 30, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14134) over 4 days, 9 additions and 9 deletions in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Connie Ooi ](https://github.com/conooi)</sub><br />

* **[htrolle-epam](https://github.com/htrolle-epam)** &mdash; updated the GCP status of one consultant<br />
  <sub>[#14147](https://github.com/flutter/website/pull/14147) merged on November 30, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14147) over 39 minutes, 1 addition and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Abdallah Shaban](https://github.com/abdallahshaban557)</sub><br />

</details>

### November 21, 2026 to November 27, 2026

<details>
<summary>18 commits...</summary>

* **[Kilian Schulte](https://github.com/schultek)** &mdash; [site_shared] Add utilities and component improvements to support dart.dev migration<br />
  <sub>[#14130](https://github.com/flutter/website/pull/14130) merged on November 25, 2026 &mdash; **Medium:** [17 comments](https://github.com/flutter/website/pull/14130) over 1 day, 381 additions and 100 deletions in 20 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; Resize WebP assets, coalesce scroll checks, and drop copy islands<br />
  <sub>[#14103](https://github.com/flutter/website/pull/14103) merged on November 23, 2026 &mdash; **Large:** [13 comments](https://github.com/flutter/website/pull/14103) over 4 days, 676 additions and 192 deletions in 22 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Abdallah Shaban](https://github.com/abdallahshaban557)** &mdash; Replace flutter.dev newsletter form with GDP Google Sign-In<br />
  <sub>[#14117](https://github.com/flutter/website/pull/14117) merged on November 23, 2026 &mdash; **Extra large:** [11 comments](https://github.com/flutter/website/pull/14117) over 1 day, 1004 additions and 733 deletions in 10 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Shams Zakhour](https://github.com/sfshaza2), [Jess K](https://github.com/jesskuras)</sub><br />

* **[Michael Thomsen](https://github.com/mit-mit)** &mdash; Support zooming/enlarging images in blog posts<br />
  <sub>[#14109](https://github.com/flutter/website/pull/14109) merged on November 23, 2026 &mdash; **Large:** [6 comments](https://github.com/flutter/website/pull/14109) over 4 days, 960 additions and 0 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Abdallah Shaban](https://github.com/abdallahshaban557), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Chris Ray Gill](https://github.com/chrisraygill)** &mdash; Add Genkit Dart and A2UI full-stack agentic UI blog post<br />
  <sub>[#14131](https://github.com/flutter/website/pull/14131) merged on November 24, 2026 &mdash; **Medium:** [6 comments](https://github.com/flutter/website/pull/14131) over 2 hours, 493 additions and 0 deletions in 7 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; Expand unrendered Liquid links and update redirect-hop URLs<br />
  <sub>[#14105](https://github.com/flutter/website/pull/14105) merged on November 23, 2026 &mdash; **Extra large:** [6 comments](https://github.com/flutter/website/pull/14105) over 4 days, 1483 additions and 1480 deletions in 92 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Sumit kumar](https://github.com/sumit-2007-git)** &mdash; docs(uiscene): remind to call super when overriding SceneDelegate met…<br />
  <sub>[#14067](https://github.com/flutter/website/pull/14067) merged on November 25, 2026 &mdash; **Small:** [17 comments](https://github.com/flutter/website/pull/14067) over 1 week, 20 additions and 1 deletion in 1 file</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Shams Zakhour](https://github.com/sfshaza2), [Muthu Ganesh](https://github.com/MuthuGCodes)</sub><br />

* **[Parker Lougheed](https://github.com/parlough)** &mdash; Give the blog index its own layout<br />
  <sub>[#14128](https://github.com/flutter/website/pull/14128) merged on November 24, 2026 &mdash; **Medium:** [4 comments](https://github.com/flutter/website/pull/14128) over 18 hours, 247 additions and 113 deletions in 11 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Parker Lougheed](https://github.com/parlough)** &mdash; Remove duplicate icon font from blog<br />
  <sub>[#14129](https://github.com/flutter/website/pull/14129) merged on November 24, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/website/pull/14129) over 11 minutes, 1 addition and 4 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Parker Lougheed](https://github.com/parlough)** &mdash; Specify image sizes and reduce layout shifts<br />
  <sub>[#14123](https://github.com/flutter/website/pull/14123) merged on November 23, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/website/pull/14123) over 2 hours, 100 additions and 23 deletions in 14 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; Use jaspr_cli as a dev_dependency with dart run<br />
  <sub>[#14141](https://github.com/flutter/website/pull/14141) merged on November 29, 2026 &mdash; **Small:** [3 comments](https://github.com/flutter/website/pull/14141) over 15 hours, 8 additions and 57 deletions in 8 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Kilian Schulte](https://github.com/schultek)** &mdash; [site_shared] Add option to preserve underscores in slugify<br />
  <sub>[#14135](https://github.com/flutter/website/pull/14135) merged on November 27, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/website/pull/14135) over 23 hours, 101 additions and 7 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Sumit kumar](https://github.com/sumit-2007-git)** &mdash; docs(android): fix duplicate apkanalyzer command, typo, and stale mul…<br />
  <sub>[#14068](https://github.com/flutter/website/pull/14068) merged on November 25, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/website/pull/14068) over 1 week, 17 additions and 60 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Touhidur Rahman ](https://github.com/isTuhin)** &mdash; Fix tutorial widget tree to show Tile under Center<br />
  <sub>[#14126](https://github.com/flutter/website/pull/14126) merged on November 24, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/website/pull/14126) over 2 hours, 1 addition and 1 deletion in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Jess K](https://github.com/jesskuras)** &mdash; Update i18n and material_ui migration docs for Flutter 3.50<br />
  <sub>[#14111](https://github.com/flutter/website/pull/14111) merged on November 23, 2026 &mdash; **Small:** [5 comments](https://github.com/flutter/website/pull/14111) over 4 days, 214 additions and 43 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Ben Konyi](https://github.com/bkonyi), [Shams Zakhour](https://github.com/sfshaza2)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; Reserve DartPad embed height before client-side hydration<br />
  <sub>[#14106](https://github.com/flutter/website/pull/14106) merged on November 23, 2026 &mdash; **Small:** [4 comments](https://github.com/flutter/website/pull/14106) over 4 days, 71 additions and 22 deletions in 4 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[Kevin Moore](https://github.com/kevmoo)** &mdash; Reduce layout shifts due to icons, fonts, and animations <br />
  <sub>[#14107](https://github.com/flutter/website/pull/14107) merged on November 23, 2026 &mdash; **Small:** [8 comments](https://github.com/flutter/website/pull/14107) over 4 days, 99 additions and 82 deletions in 15 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Parker Lougheed](https://github.com/parlough)</sub><br />

* **[htrolle-epam](https://github.com/htrolle-epam)** &mdash; added 1 image and 1 new consultant<br />
  <sub>[#14119](https://github.com/flutter/website/pull/14119) merged on November 23, 2026 &mdash; **Small:** [6 comments](https://github.com/flutter/website/pull/14119) over 13 minutes, 11 additions and 0 deletions in 2 files</sub><br />
  <sub>Reviewed by: [gemini-code-assist](https://github.com/apps/gemini-code-assist), [Abdallah Shaban](https://github.com/abdallahshaban557)</sub><br />

</details>

## flutter/core-packages

