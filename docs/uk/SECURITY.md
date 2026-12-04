<!--
SPDX-FileCopyrightText: 2026 Damián Búho <damian.buho@proton.me>
SPDX-License-Identifier: MIT
pf-cli-managed: yes
-->

<!-- textlint-disable terminology,common-misspellings -->
[English](../../SECURITY.md) · [Español](../es/SECURITY.md)

# Політика безпеки

## Як повідомити про вразливість

**Не повідомляйте про вразливості безпеки через публічні задачі, обговорення або запити на зміну.**

Зробіть це, написавши на **<damian.buho@proton.me>**.

Додайте стільки з наведеного, скільки зможете — це допоможе нам швидше розсортувати та вирішити повідомлення:

- Тип проблеми (наприклад переповнення буфера, ін'єкція SQL, cross-site scripting)
- Версію або версії, яких це стосується
- Вплив проблеми, зокрема як зловмисник може її використати
- Покрокові інструкції для відтворення проблеми
- Розташування відповідного вихідного коду (тег, гілка, коміт або пряме URL)
- Повні шляхи файлів вихідного коду, пов'язаних із проблемою
- Будь-яку конфігурацію, необхідну для відтворення проблеми
- Відповідні файли журналів, якщо можливо
- Доказ концепції або код експлойту, якщо можливо

Ми прагнемо підтвердити отримання повідомлення протягом 30 днів і
скоординувати розкриття, щойно буде готове виправлення.

## Шифрування повідомлення

Якщо ви хочете надіслати нам зашифроване повідомлення, виконайте ці кроки.

Імпортуйте наш відкритий ключ:

```sh
gpg --keyserver keys.openpgp.org --recv-keys B64C122EE16C3746
```

Перевірте, що відбиток збігається, перш ніж довіритися йому:

```sh
gpg --fingerprint B64C122EE16C3746
```

Вивід має показати:

```text
6F19 7084 3C9E 8406 AD70  0467 B64C 122E E16C 3746
```

Зашифруйте своє повідомлення для нас:

```sh
gpg --encrypt --armor --recipient B64C122EE16C3746 message.txt
```

## Винагорода за вразливості

F5M / I2P Reseed наразі не має програми винагород за вразливості. Проте ми цінуємо
відповідальні повідомлення — див. канал контакту вище.

## Визнані вразливості

Наведені знахідки переглянуто та навмисно придушено (виправлення залежить від
наступного випуску upstream-проєкту, або повідомлення не стосується цього проєкту):

| ID | Причина |
| --- | --- |
| [CVE-2025-47913](https://nvd.nist.gov/vuln/detail/CVE-2025-47913) | blocked by upstream |
| [CVE-2026-25681](https://nvd.nist.gov/vuln/detail/CVE-2026-25681) | blocked by upstream |
| [CVE-2026-27136](https://nvd.nist.gov/vuln/detail/CVE-2026-27136) | blocked by upstream |
| [CVE-2026-33814](https://nvd.nist.gov/vuln/detail/CVE-2026-33814) | blocked by upstream |
| [CVE-2026-39821](https://nvd.nist.gov/vuln/detail/CVE-2026-39821) | blocked by upstream |
| [CVE-2026-39827](https://nvd.nist.gov/vuln/detail/CVE-2026-39827) | blocked by upstream |
| [CVE-2026-39828](https://nvd.nist.gov/vuln/detail/CVE-2026-39828) | blocked by upstream |
| [CVE-2026-39829](https://nvd.nist.gov/vuln/detail/CVE-2026-39829) | blocked by upstream |
| [CVE-2026-39830](https://nvd.nist.gov/vuln/detail/CVE-2026-39830) | blocked by upstream |
| [CVE-2026-39831](https://nvd.nist.gov/vuln/detail/CVE-2026-39831) | blocked by upstream |
| [CVE-2026-39832](https://nvd.nist.gov/vuln/detail/CVE-2026-39832) | blocked by upstream |
| [CVE-2026-39833](https://nvd.nist.gov/vuln/detail/CVE-2026-39833) | blocked by upstream |
| [CVE-2026-39834](https://nvd.nist.gov/vuln/detail/CVE-2026-39834) | blocked by upstream |
| [CVE-2026-39835](https://nvd.nist.gov/vuln/detail/CVE-2026-39835) | blocked by upstream |
| [CVE-2026-40611](https://nvd.nist.gov/vuln/detail/CVE-2026-40611) | unfixable upstream dependency; fixable only via upstream release |
| [CVE-2026-42502](https://nvd.nist.gov/vuln/detail/CVE-2026-42502) | blocked by upstream |
| [CVE-2026-42508](https://nvd.nist.gov/vuln/detail/CVE-2026-42508) | blocked by upstream |
| [CVE-2026-46595](https://nvd.nist.gov/vuln/detail/CVE-2026-46595) | blocked by upstream |
| [CVE-2026-46597](https://nvd.nist.gov/vuln/detail/CVE-2026-46597) | blocked by upstream |
| [CVE-2026-46600](https://nvd.nist.gov/vuln/detail/CVE-2026-46600) | blocked by upstream |
| [CVE-2026-56851](https://nvd.nist.gov/vuln/detail/CVE-2026-56851) | blocked by upstream |
| [CVE-2026-56852](https://nvd.nist.gov/vuln/detail/CVE-2026-56852) | blocked by upstream |
| [CVE-2026-56854](https://nvd.nist.gov/vuln/detail/CVE-2026-56854) | blocked by upstream |
| [CVE-2026-56855](https://nvd.nist.gov/vuln/detail/CVE-2026-56855) | blocked by upstream |
| [CVE-2026-78659](https://nvd.nist.gov/vuln/detail/CVE-2026-78659) | blocked by upstream |
| [CVE-2026-78660](https://nvd.nist.gov/vuln/detail/CVE-2026-78660) | blocked by upstream |
| [CVE-2026-78661](https://nvd.nist.gov/vuln/detail/CVE-2026-78661) | blocked by upstream |
| [CVE-2026-78662](https://nvd.nist.gov/vuln/detail/CVE-2026-78662) | blocked by upstream |
| [CVE-2026-78663](https://nvd.nist.gov/vuln/detail/CVE-2026-78663) | blocked by upstream |
| [CVE-2026-78669](https://nvd.nist.gov/vuln/detail/CVE-2026-78669) | blocked by upstream |
| [CVE-2026-97032](https://nvd.nist.gov/vuln/detail/CVE-2026-97032) | blocked by upstream |
| [CVE-2026-116587](https://nvd.nist.gov/vuln/detail/CVE-2026-116587) | blocked by upstream |
| [GHSA-5cgq-3rg8-m6cv](https://github.com/advisories/GHSA-5cgq-3rg8-m6cv) | blocked by upstream |
| [GHSA-45gg-vh54-h5m9](https://github.com/advisories/GHSA-45gg-vh54-h5m9) | blocked by upstream |
| [GHSA-56w8-48fp-6mgv](https://github.com/advisories/GHSA-56w8-48fp-6mgv) | blocked by upstream |
| [GHSA-78mq-xcr3-xm33](https://github.com/advisories/GHSA-78mq-xcr3-xm33) | blocked by upstream |
| [GHSA-89gr-r52h-f8rx](https://github.com/advisories/GHSA-89gr-r52h-f8rx) | blocked by upstream |
| [GHSA-f5wc-c3c7-36mc](https://github.com/advisories/GHSA-f5wc-c3c7-36mc) | blocked by upstream |
| [GHSA-jppx-rxg9-jmrx](https://github.com/advisories/GHSA-jppx-rxg9-jmrx) | blocked by upstream |
| [GHSA-mgcc-cww5-fp2q](https://github.com/advisories/GHSA-mgcc-cww5-fp2q) | blocked by upstream |
| [GHSA-q4h4-gmj2-qvw2](https://github.com/advisories/GHSA-q4h4-gmj2-qvw2) | blocked by upstream |
| [GHSA-qpw4-5x99-6vjp](https://github.com/advisories/GHSA-qpw4-5x99-6vjp) | blocked by upstream |
| [GHSA-qqx8-2xmm-jrv8](https://github.com/advisories/GHSA-qqx8-2xmm-jrv8) | unfixable upstream dependency; fixable only via upstream release |
| [GHSA-rm3j-f69w-wqmq](https://github.com/advisories/GHSA-rm3j-f69w-wqmq) | blocked by upstream |
| [GHSA-vgwf-h737-ff37](https://github.com/advisories/GHSA-vgwf-h737-ff37) | blocked by upstream |
| [GHSA-w879-237q-wc7r](https://github.com/advisories/GHSA-w879-237q-wc7r) | blocked by upstream |
| [GHSA-x527-x647-q7gg](https://github.com/advisories/GHSA-x527-x647-q7gg) | blocked by upstream |
| [GO-2025-4116](https://pkg.go.dev/vuln/GO-2025-4116) | blocked by upstream |
| [GO-2026-4918](https://pkg.go.dev/vuln/GO-2026-4918) | blocked by upstream |
| [GO-2026-5005](https://pkg.go.dev/vuln/GO-2026-5005) | blocked by upstream |
| [GO-2026-5006](https://pkg.go.dev/vuln/GO-2026-5006) | blocked by upstream |
| [GO-2026-5013](https://pkg.go.dev/vuln/GO-2026-5013) | blocked by upstream |
| [GO-2026-5014](https://pkg.go.dev/vuln/GO-2026-5014) | blocked by upstream |
| [GO-2026-5015](https://pkg.go.dev/vuln/GO-2026-5015) | blocked by upstream |
| [GO-2026-5017](https://pkg.go.dev/vuln/GO-2026-5017) | blocked by upstream |
| [GO-2026-5018](https://pkg.go.dev/vuln/GO-2026-5018) | blocked by upstream |
| [GO-2026-5019](https://pkg.go.dev/vuln/GO-2026-5019) | blocked by upstream |
| [GO-2026-5020](https://pkg.go.dev/vuln/GO-2026-5020) | blocked by upstream |
| [GO-2026-5021](https://pkg.go.dev/vuln/GO-2026-5021) | blocked by upstream |
| [GO-2026-5023](https://pkg.go.dev/vuln/GO-2026-5023) | blocked by upstream |
| [GO-2026-5026](https://pkg.go.dev/vuln/GO-2026-5026) | blocked by upstream |
| [GO-2026-5027](https://pkg.go.dev/vuln/GO-2026-5027) | blocked by upstream |
| [GO-2026-5029](https://pkg.go.dev/vuln/GO-2026-5029) | blocked by upstream |
| [GO-2026-5030](https://pkg.go.dev/vuln/GO-2026-5030) | blocked by upstream |
| [GO-2026-5942](https://pkg.go.dev/vuln/GO-2026-5942) | blocked by upstream |
| [GO-2026-5970](https://pkg.go.dev/vuln/GO-2026-5970) | blocked by upstream |
| [GO-2026-6303](https://pkg.go.dev/vuln/GO-2026-6303) | blocked by upstream |
| [GO-2026-6354](https://pkg.go.dev/vuln/GO-2026-6354) | blocked by upstream |
| [GO-2026-6355](https://pkg.go.dev/vuln/GO-2026-6355) | blocked by upstream |
| [GO-2026-6603](https://pkg.go.dev/vuln/GO-2026-6603) | blocked by upstream |
| [GO-2026-6610](https://pkg.go.dev/vuln/GO-2026-6610) | blocked by upstream |
| [GO-2026-6611](https://pkg.go.dev/vuln/GO-2026-6611) | blocked by upstream |
| [GO-2026-6612](https://pkg.go.dev/vuln/GO-2026-6612) | blocked by upstream |
| [GO-2026-6617](https://pkg.go.dev/vuln/GO-2026-6617) | blocked by upstream |
| [GO-2026-6629](https://pkg.go.dev/vuln/GO-2026-6629) | blocked by upstream |
| [GO-2026-6860](https://pkg.go.dev/vuln/GO-2026-6860) | blocked by upstream |
| [KSV-0021](https://avd.aquasec.com/misconfig/ksv-0021) | by design, generated charts run in group 0 so b19 images start under any uid |
| [KSV-0116](https://avd.aquasec.com/misconfig/ksv-0116) | by design, generated charts run in group 0 so b19 images start under any uid |

<!-- textlint-enable -->
