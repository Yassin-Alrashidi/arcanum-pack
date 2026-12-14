# ARCANUM — باك الريسورسز

الفولدر ده فيه كل اللي ترخيصه يسمح إنه يبقى معاك وينزل جوه اللعبة: أنيميشن الزحمة، الكاميرا، موديلات المدينة والطبيعة، ومكتبة الأفلام بالكود. كل حاجة هنا اتجربت على **Godot 4.5.1** قبل ما تتبعت.

اللي مش هنا مقصود: أي باك ترخيصه بيمنع إعادة التوزيع (itch.io والباكات المدفوعة) هتلاقيه في آخر ملف ده بلينكه وسعره، تجيبه إنت.

## التنزيل وفك الضغط

نزّل الملف `ARCANUM-PACK.zip` من صفحة الريلز، وفك ضغطه في أي مكان (مثلاً على الديسكتوب). هيطلعلك فولدر اسمه **`ARCANUM-PACK`** — ده الباك كله. متغيرش أسماء الفولدرات اللي جوّه، لأن مثبّت hermes بيدور على مسار `films/cpp-3d-styles/skills` بالاسم.

## الخريطة

| المسار | إيه ده | الترخيص |
|---|---|---|
| `game/01-animated-multimesh/` | آلاف الشخصيات المتحركة في draw call واحد | MIT |
| `game/02-phantom-camera/` | كاميرا احترافية زي Cinemachine | MIT |
| `game/03-kenney-city-kit-roads/` | شوارع وكباري وأنفاق، 95 موديل | CC0 |
| `game/04-kenney-nature-kit/` | شجر وصخور ونبات، 329 موديل | CC0 |
| `films/cpp-3d-styles/` | 630 ستايل فيلم + 15 فيلم طويل + السكل | MIT |
| `hermes/` | مثبّت واحد يحط السكلات في hermes | — |
| `CREDITS.md` | نص الاعتراف المطلوب لو نشرت اللعبة | — |
| `LICENSES/` | نصوص التراخيص الأصلية لكل حاجة | — |

---

## 1. `game/01-animated-multimesh` — AnimatedMultimeshInstance3D

**بيعمل إيه:** بيدى كل نسخة من الـMultiMesh أنيميشن خاص بيها، مع blending بين الأنيميشنات. يعني زحمة آلاف الشخصيات كل واحدة بتتحرك لوحدها، في draw call واحد. ده الحل الصح للزحمة على كارت 4 جيجا.

**إزاي تضيفه في 4.5.1:**

1. انسخ فولدر `addons/animated_multimeshinstance3d` من هنا جوّه مجلد `addons/` في مشروعك.
2. **خد بالك:** ده **مش بلجن** — مش هتلاقيه في Project Settings > Plugins. هو class مسجّل اسمه `AnimatedMultiMeshInstance3D` (بحرف M كبير في Mesh، مش Multimesh). هتلاقيه في Add Node.
3. ضيف الـnode، واعمل drag لمشهد (PackedScene) فيه `AnimationPlayer` و`MeshInstance3D` في خانة **Packed Animation**، وبعدها اضغط **Bake**.
4. بعد الـBake: عيّن عدد النسخ (instance count) والتحويلات، وحدد الـAlbedo texture في الـShaderMaterial بإيدك — مش بيتحدد لوحده.
5. عايز تشوف النتيجة بسرعة؟ ضيف node اسمه `BulkAnimatedMultimeshControl`، حدد الـmultimesh كـtarget، واضغط Update.

**حدوده (كلام صاحب الأداة، ومهم):** سطح واحد بس للميش (لو الميش فيه أكتر من surface هيتعمل الأول بس)؛ حد أقصى 8192 vertex و8192 frame للبيك؛ مفيش LOD ولا culling لكل نسخة؛ والـblending مش شغال في Compatibility renderer. الموديلات اللي أقل من 500 vertex هي اللي بتدّي حوالي 50 ألف نسخة على 100 فريم.

## 2. `game/02-phantom-camera` — Phantom Camera 0.12.1.1

**بيعمل إيه:** كاميرا احترافية: تتبع، انتقالات ناعمة بين زوايا، shake، framing على الأهداف. بديل Cinemachine في Godot.

**إزاي تضيفه في 4.5.1:**

1. انسخ فولدر `addons/phantom_camera` في مشروعك.
2. Project > Project Settings > **Plugins** وفعّل **Phantom Camera**.
3. هتلاقي تاب **Phantom Camera** تحت في الإديتور (اتأكدت من ده بالصورة).
4. في المشهد: ضيف `PhantomCameraHost`، وبعدها `PhantomCamera3D` لكل زاوية، وكل واحدة ليها Priority — الأعلى هو اللي شغال، والانتقال بينهم بيتعمل بالـtween.

## 3 و 4. `game/03-kenney-city-kit-roads` و `game/04-kenney-nature-kit` — Kenney

**الترخيص:** CC0. استخدمهم تجاري أو شخصي، من غير أي شرط، ومش مطلوب credit (بس لو كتبت "Kenney — kenney.nl" ده لطف مش إلزامي).

- City Kit Roads **2.2** — طرق، كباري، أنفاق، لوحات، إشارات. 95 موديل GLB.
- Nature Kit **2.1** — شجر، صخور، نبات، تربة. 329 موديل.

**إزاي تضيفهم:** استخدم مجلد **`Models/GLB format`** (في Nature Kit اسمه `GLTF format`). جرّبت استيراد ملفات من الاتنين في 4.5.1 واشتغلوا من غير أي إضافة. انسخ مجلد الـGLB ومعاه مجلد `Textures` جوّه المشروع وسيب Godot يستورد. فيهم كمان FBX وOBJ لو محتاجهم لبرنامج تاني.

**نصيحة:** متسحبش الـ3000 ملف كلهم في المشروع مرة واحدة — ابدأ بالمجموعة اللي هتحطها في المشهد فعلاً.

## 5. `films/cpp-3d-styles` — الأفلام بالكود

**إيه ده:** ريبو MIT فيه 630 ستايل، كل ستايل فيلم 6 ثواني + وصفة مكتوبة + كود C++ اللي عمله، و15 فيلم طويل. الشغل هنا بالكود: تعدّل حركة واحدة والباقي مايبوظش، ومفيش بلندر ومفيش كارت شاشة.

**البحث والعرض (بايثون عادي، من غير أي مكتبة) — من جوّه الفولدر:**

```
python3 styles.py show 503
python3 styles.py find "rain soaked neon reflections"
python3 styles.py code 503
python3 styles.py extract 503 ./study
```

**الرندر محتاج:** `clang++` (C++20) و`ffmpeg` فيه libx264. على ويندوز: WSL (`sudo apt update && sudo apt install -y clang ffmpeg python3`). على لينكس: نفس السطر.

**الفيلم الطويل:** `films/night-shift` (13 فيلم، 23 دقيقة و44 ثانية)، `films/twelve-steps-from-the-sea` (20 شوط في هونج كونج)، `films/parkour`.

## 6. `hermes/` — التركيب في hermes

دوس دبل كليك على **`INSTALL-HERMES-SKILLS.bat`**. بيفتح كونسول إنجليزي بيقوله بيعمل إيه خطوة خطوة، وبينسخ السكلات في `C:\Users\<اسمك>\AppData\Local\hermes\skills` (نفس مكان سكلاتك الحالية)، وفي الآخر بيطلعلك نافذة بالعربي بتقولك خلص، وبيكتب تقرير على الديسكتوب باسم `ARCANUM-hermes-report.txt`: إيه اللي اتسطّب، وإيه اللي ناقص عندك (بايثون / clang / ffmpeg).

السكلات اللي بيسطّبها:

- `code-to-video-cpp` — سكل الأفلام بالكود، ومعاها المكتبة كاملة (630 وصفة + الـsqlite). بيتاخد من `films/cpp-3d-styles/skills` جوّه الباك.
- `arcanum-assets` — سكل صغيرة بتقول لهيرمز إيه اللي في الباك ده وإزاي يستخدمه، عشان لو سألته «هات الكاميرا» يعرف فين.

لو الـbat اتوقف قبل ما يخلص: اتأكد إنك فكيت الباك كله في فولدر واحد، وإن الفولدر اسمه `ARCANUM-PACK`.

## حاجات مش في الفولدر — تجيبها بنفسك

كل دول ترخيصهم أو طريقة توزيعهم مش بتسمح إنهم يبقوا جوه باك زي ده:

| الحاجة | السعر | اللينك | ليه بره |
|---|---|---|---|
| KinemIQ — 460 أنيميشن (175 CC0، 170 CC BY 4.0، 115 CC BY 3.0) | مجاني | https://kinemiq.app/free-game-animations/ | التحميل ملف ملف من الـStudio بحساب، مش باك واحد |
| Mixamo | مجاني بحساب Adobe | https://www.mixamo.com/ | محتاج حساب، والتحميل فردي |
| Sonniss GDC Audio Bundle | مجاني، 7 جيجا | https://sonniss.com/gameaudiogdc | حجم + توزيعه من عندهم |
| Toon & Outline (شيدرز أنمي) | 10 دولار | https://ewer22.itch.io/toon-outline-godot | مدفوع على itch.io |
| Stylized Anime Combat VFX | 2.99 دولار | https://nauticgames-studio.itch.io/stylized-anime-combat-vfx | مدفوع على itch.io |
| Town Life (زحمة وعربيات) | 10.39 دولار | itch.io | مدفوع |
| ActorCore | 29 دولار/شهر | https://actorcore.reallusion.com | اشتراك |
| EDGEFLUX Lite (trails وسلاش) | مجاني MIT | https://gennai.itch.io/edgeflux-lite | مجاني بس توزيعه من itch |

**تحذير مهم:** الباكات دي متجربة على نسخ مختلفة من Godot، ومش مضمون إنها كلها متجربة على 4.5.1. نزّل الديمو المجاني وجرّبه قبل ما تدفع أي حاجة.

## اللي اتجرب فعلاً

- Godot **4.5.1** (Linux build): المشروع اتفتح، البلجن اتفعّل، والتاب ظهر في الإديتور.
- كلاسات الأداتين ظهرت واشتغلت: `AnimatedMultiMeshInstance3D`، `BulkAnimatedMultimeshControl`، `MultimeshAnimationData`، `PhantomCamera3D`، `PhantomCamera2D`، `PhantomCameraHost`، والـshader بتاع الفيرتكس لودي.
- موديلات GLB من Kenney (مدينة وطبيعة) استوردت في 4.5.1 من غير أخطاء.
- `python3 styles.py show 503` طلع وصفة الستايل كاملة.
