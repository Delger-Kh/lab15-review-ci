# Лаб 15 — Git workflow, PR review, CI

**Оюутан:** Хоролмаа Дэлгэр (Х.Дэлгэр) · **Оюутны код:** B222270835 · **GitHub:** [Delger-Kh](https://github.com/Delger-Kh)
**Хичээл:** F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026)
**Хувилбар:** ганцаарчилсан (Хэсэг 3-ын нөөц хувилбар — өөрийн PR-ын review + AI review)

## Орчин (`results/versions.txt`)

```
java version "24.0.2" 2025-07-15
Java(TM) SE Runtime Environment (build 24.0.2+12-54)
Java HotSpot(TM) 64-Bit Server VM (build 24.0.2+12-54, mixed mode, sharing)
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\tools\apache-maven-3.9.16
Java version: 24.0.2, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-24
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows"
```

Локал дээр JDK 24, CI дээр JDK 17 (Temurin) ажилладаг. JaCoCo 0.8.12 нь JDK 24-ийн дотоод классуудыг (class file major version 68) instrument хийж чаддаггүй тул локал логт `IllegalClassFormatException` гэсэн анхааруулга гардаг; энэ нь зөвхөн JDK-ийн дотоод классуудад хамаарах бөгөөд манай кодын хамралтын хэмжилтэд нөлөөлөөгүй (тест, хамралтын дүн CI-тай таарсан).

Эхлэлийн шалгалт (`results/mvn-verify-start.txt`): `You have 0 Checkstyle violations`, `Tests run: 4, Failures: 0`, `All coverage checks have been met`, `BUILD SUCCESS`.

## CI-ийн хаалганууд (`mvn -B verify`)

1. **Checkstyle** (`validate` үе шат) — кодын хэв маяг (`checkstyle.xml`), зөрчил байвал шууд улаан
2. **Surefire** (`test` үе шат) — нэгжийн тестүүд, нэг ч тест унавал улаан
3. **JaCoCo** (`verify` үе шат) — шугамын хамралт **80%-иас доош** бол улаан

## Хэсэг 1: Хамгаалагдсан main

Settings → Rules → Rulesets → `protect-main` ruleset-ийн тохиргоо:

- Enforcement status: **Active**
- Target branches: **Default** (`main`)
- Bypass list: **хоосон**
- ✅ Require a pull request before merging — Required approvals: **0** (ганцаараа; GitHub авторыг өөрийн PR-ыг approve хийлгэдэггүй)
- ✅ Require status checks to pass — required check: **`build`** (GitHub Actions)
- ✅ Require branches to be up to date before merging
- ✅ Block force pushes
- ✅ Restrict deletions

`main` руу шууд push хийх оролдлогын татгалзсан гаралт (`results/direct-push-rejected.txt`):

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
error: failed to push some refs to 'https://github.com/Delger-Kh/lab15-review-ci.git'
```

**Тэмдэглэл:** Эхний удаа ruleset-ийг үүсгэхээс өмнө шалгалтын push хийсэн тул `test: direct push to main` (ddd17e4) commit `main`-д орчихсон. Үүнийг force push хийлгүйгээр `git revert` (d533abb)-ээр буцааж, ruleset-ийг идэвхжүүлсний дараа шалгалтыг давтан хийхэд дээрх татгалзал гарсан. Түүхийг устгаагүй — алдаа ба засвар хоёулаа commit-уудад харагдана.

## Хэсэг 2–3: PR #1 — multiply, divide + review

**PR #1:** https://github.com/Delger-Kh/lab15-review-ci/pull/1

- `multiply(a, b)` — `Math.multiplyExact` ашигладаг тул int халилт үед `ArithmeticException` шиднэ
- `divide(a, b)` — `b == 0` үед `IllegalArgumentException("0-д хуваах боломжгүй")`, үр дүн 0 руу таслагдана (`divide(-7, 2) == -3`)
- Тестүүд: multiply-д 4 (эерэг, 0, сөрөг, халилт), divide-д 5 (энгийн, таслагдах хуваалт, сөрөг хуваагч, хуваагдагч 0, `assertThrows`-оор 0-д хуваах) — нийт 13 тест (`results/mvn-verify-pr1.txt`: `Tests run: 13, Failures: 0`, `BUILD SUCCESS`)

Review-г ганцаарчилсан хувилбараар хийсэн: PR-аа `review-checklist.md`-ийн 6 чиглэлээр шалгаж мөрөн дээр inline сэтгэгдэл бичсэн, мөн diff-ийг AI туслахаар (Claude) review хийлгэж, гаралтыг `review-ai.md`-д хадгалсан.

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| `return a * b;` — `multiply(Integer.MAX_VALUE, 2)` int халиад чимээгүй `-2` буцаана | 1. Зөв байдал | **Зассан** (3a33ca8): `Math.multiplyExact` болгож, `multiplyOverflowThrows` тест нэмсэн |
| `return a / b;` — `divide(Integer.MIN_VALUE, -1)` халилт үүсгэнэ | 1. Зөв байдал | **Няцаасан**: Java 17-д `Math.divideExact` байхгүй (Java 18+), энэ нь Java-гийн `/` операторын стандарт зан төлөв; Javadoc-д хязгаарлалт болгон тэмдэглэсэн |
| `divideTruncatesTowardZero` — сөрөг хуваагч `divide(7, -2)` тестлэгдээгүй | 2. Тестүүд | **Зассан** (3a33ca8): `divideNegativeDivisor` тест нэмсэн (`divide(7, -2) == -3`) |
| AI №4: PR-д `results/` лог файлууд орсон нь "жижиг, нэг зорилготой PR" зарчмыг зөрчинө | 6. Процесс | **Няцаасан** (худал дохио): лабын заавар Хэсэг 1-ийн `results/`-ийг PR #1-д нэмэхийг шаарддаг; `main` хамгаалагдсан тул өөр замаар оруулах боломжгүй |

PR #1 нь ногоон CI-тай, бүх сэтгэгдэлд хариулсны дараа **Squash and merge**-ээр merge хийгдсэн.

## Хэсэг 4: PR #2 — улаан CI-ийг зориуд үзэх

**PR #2:** https://github.com/Delger-Kh/lab15-review-ci/pull/2

| Commit | Төлөв | Унасан хаалга | Лог |
|---|---|---|---|
| 8c9a501 `feat: percent (deliberately bad)` | ❌ улаан | 1. Checkstyle | `results/pr2-1-checkstyle.txt` |
| 623f04a `style: fix checkstyle violations in percentOf (still untested)` | ❌ улаан | 3. JaCoCo | `results/pr2-2-coverage.txt` |
| 3a62c89 `test: percentOf tests incl. b == 0 branch` | ✅ ногоон | — | `results/pr2-3-green.txt` |

**1-р commit — Checkstyle-ийн зөрчлүүд** (`results/pr2-1-checkstyle.txt`):

```
Calculator.java:[44,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
Calculator.java:[45,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
Calculator.java:[46,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
Calculator.java:[46,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
Calculator.java:[46,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
Calculator.java:[46,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations.
```

**2-р commit — JaCoCo** (`results/pr2-2-coverage.txt`): хэв маягийг засахад Checkstyle ба тестүүд давсан ч тестгүй 3 мөрийн улмаас хамралтын хаалга унасан:

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

Тооцоо: класст 10 мөр хэмжигддэг (байгуулагч, add, subtract, multiply, divide-ийн 3, percentOf-ийн 3); percentOf-ийн 3 мөр тестгүй тул 7/10 = 0.70 < 0.80.

**3-р commit — ногоон** (`results/pr2-3-green.txt`): `percentOf`-д 3 тест (энгийн `1/4 = 25%`, бутархай `1/3`, `b == 0` салаа) нэмсний дараа:

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

**Яагаад эхний логт JaCoCo гараагүй вэ?** Maven-ий lifecycle үе шатууд дарааллаараа ажилладаг: `validate → compile → test → package → verify`. Checkstyle-ийн `check` goal нь хамгийн эхний `validate` үе шатанд холбогдсон бөгөөд `failOnViolation=true` тул зөрчил олмогц build тэр дороо зогсдог. Иймээс `test` (Surefire, JaCoCo agent) болон `verify` (JaCoCo report/check) үе шатууд огт ажиллаагүй — хамралтыг хэмжих тест ажиллаагүй тул JaCoCo-гийн мөр логт гарах боломжгүй. Хэв маягийг засах хүртэл дараагийн хаалганы асуудал далд байсан нь хаалгуудыг нэг нэгээр нь харах шалтгаан болсон.

PR #2-ын Checks таб дээр commit бүрийн улаан → улаан → ногоон түүх хадгалагдсан бөгөөд улаан үед `Squash and merge` товч түгжигдсэн байсан. Ногоон болсны дараа self-review сэтгэгдэл бичээд merge хийсэн.

## Дүгнэлт

Review нь CI барьж чадахгүй зүйлийг олсон: `multiply`-ийн int халилт болон `divide(Integer.MIN_VALUE, -1)` нь Checkstyle, тест, хамралт гурвыг бүгдийг нь давж ногоон CI-тай байсан ч буруу үр дүн өгч болох логикийн алдаа байв — хамралт 100% байсан ч тест нь буруу утгыг шалгаагүй л бол CI үүнийг мэдэхгүй. Харин CI нь хүний нүдэнд амархан алгасагддаг механик зүйлсийг алгасалгүй барьсан: `a*100.0/b` дахь 4 зайны зөрчил, `{}`-гүй `if`, тестгүй 3 мөр (0.70 хамралт) зэргийг нэг ч удаа ядрахгүйгээр, commit бүр дээр давтан шалгасан. Хоёулаа хэрэгтэй: CI нь "дүрмийг баримталсан уу" гэдгийг, review нь "зөв зүйл хийж байна уу" гэдгийг шалгадаг. Лекц 15-ын "жижиг PR, түргэн эргэлт" зарчим миний туршлагаар батлагдсан — PR #1, #2 хоёулаа 200 мөрөөс бага тул diff-ийг бүтнээр нь уншиж, олдвор бүрийг тодорхой мөр дээр бичих боломжтой байсан, CI-ийн хариу 20 секундэд ирсэн. AI review-ийн 4 бодит олдвороос 1 нь (25%) лабын нөхцөлийг мэдэхгүйгээс үүссэн худал дохио байсан нь Лекц 15-д дурдсан ~25%-тай таарч, AI-ийн олдвор бүрийг шүүж хүлээн авах хэрэгтэйг харуулсан. Мөн ruleset-ийг идэвхжүүлэхээс өмнө хийсэн шалгалтын push `main`-д орчихсон нь хамгаалалтыг эхэлж тохируулах ёстойг практикаар ойлгуулсан. Энэ процессыг (хамгаалагдсан main, PR + CI хаалга, checklist-ээр review) курсын болон дипломын төслүүддээ хэрэглэнэ — ялангуяа багаар ажиллах үед хэн нэгний кодыг шалгалтгүй main-д орохоос сэргийлдэг.

## Локал ажиллуулах

```bash
mvn -B verify
```

## Ажлын урсгал

Шууд `main`-д push хийхгүй! Feature branch → PR → review → CI ногоон → merge. PR бүрийг `review-checklist.md`-ээр шалгана. Энэ README-г мөн PR #3-аар (`docs/report`) merge хийсэн.
