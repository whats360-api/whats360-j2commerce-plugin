# Listing text — Whats360 Order Alerts for J2Commerce

Copy-paste blocks for the directory pages. Nothing here is published automatically: paste a block into the page yourself, in the field the heading names.

| Block | Where it goes |
|---|---|
| Short description | The one-line summary a directory shows in search results and at the top of the page |
| Long description | The body of the listing page |
| Feature bullets | The feature list, under the long description |
| Directory fields | Version, licence, platform and links, for the submission form |

## English

### Short description

```text
WhatsApp order alerts for J2Commerce on Joomla 6: every new order, confirmation, shipment, delivery, cancellation and refund sent to the shop owner's phone through your own Whats360 account, with your own template.
```

### Long description

```text
Whats360 Order Alerts sends a WhatsApp message to the shop owner or team at each order moment in J2Commerce, the successor of J2Store, and records every attempt on a log screen inside Joomla.

Six moments, one switch each: created, confirmed, shipped, delivered, cancelled and refunded. All are off except created, so a new shop messages about one moment until its owner asks for more. A status that is none of the six is not silent: the plugin writes one skipped row naming the order and the status, so a merchant can see that the event arrived and that it was not sent.

The message text is your own, with nine placeholders: customer name, order number, order total with its currency, store name, order date, order link, items count, payment method and order status. A placeholder with no value takes its label with it, so nobody receives "Total: .". One text per moment and per language on the Templates tab, and the plugin picks the order's language, then the same language without its region, then the first box that is not empty, then the single message on the Plugin tab.

Two connection modes. **Direct API** sends with your account token and device, and a send counts as sent only when the service answers success: true. **HookURL** posts to an Incoming webhook you created, holds no token on the site at all, and reads your receiver's answer through a documented list of shapes; a 200 whose body does not say whether a message went out is logged as failed rather than claimed as sent.

A read-only message log shows the moment, the order, the recipient, the status, the HTTP code, the exact text, the reason a send was skipped and the service's raw answer with every secret removed. It opens for Super Users only.

Nothing is sent twice: for one order, one moment and one number the first row is written and the next attempt is refused, except after a definite failure (a 4xx, a 5xx or no answer), where a retry is allowed because the previous attempt provably did not land.

A test button sends one real message through the selected transport and shows the service's answer. An optional AI tab writes a draft with your own Google Gemini key and never sends or saves it.

The plugin reads the order events and never changes an order, a price, a status or customer data. The package carries its own update feed, so new versions arrive where every other Joomla extension update arrives.

Requirements: Joomla 6.x (tested on 6.2.2), J2Commerce 6.x (tested on 6.7.0), PHP 8.1 or later, and a Whats360 account with a token and a device (or an Incoming webhook).
```

### Feature bullets

```text
* Six order moments with one switch each, mapped to the J2Commerce status types behind them
* Your own template with nine placeholders, one text per moment and per language
* Two connection modes: Direct API (token and device) or HookURL, which keeps no token on the site
* A documented answer check for both modes: a send counts as sent only when the answer says so
* Read-only log with the HTTP code, the exact text, the reason for every skip and the service's raw answer, cleaned of every secret
* Duplicate protection per order, moment and number, with a retry allowed only after a definite failure
* Skipped row naming the status when an order moves to a status that is not one of the six
* Test button that sends one real message and shows the answer as it came
* AI drafts tab with your own Google Gemini key; it never sends and never saves
* Self-hosted update feed, so Joomla shows new versions
* Joomla 6 only, built and tested on 6.2.2 with J2Commerce 6.7.0
* GPL-2.0-or-later, free
```

### Directory fields

| Field | Value |
|---|---|
| Extension name | Whats360 Order Alerts for J2Commerce |
| Element | `pkg_whats360_j2c_alerts` |
| Version | 1.0.1 |
| Joomla | 6 |
| PHP | 8.1 or later |
| Store | J2Commerce 6.x (tested on 6.7.0) |
| Licence | GNU GPL v2 or later |
| JED listing | 18375 — pending review |
| Support | https://whats360.live/user/tickets |

---

## العربية

### وصف قصير

```text
تنبيهات طلبات واتساب لـ J2Commerce على جوملا 6: كل طلب جديد وتأكيد وشحن وتسليم وإلغاء واسترجاع يصل إلى هاتف صاحب المتجر عبر حساب Whats360 الخاص بك، بقالبك أنت.
```

### وصف طويل

```text
ترسل الإضافة رسالة واتساب إلى صاحب المتجر أو الفريق عند كل لحظة في طلب J2Commerce، خليفة J2Store، وتسجّل كل محاولة على شاشة سجل داخل جوملا.

وست لحظات، لكل واحدة مفتاح: إنشاء، تأكيد، شحن، تسليم، إلغاء، استرجاع. وكلها مغلقة إلا الإنشاء، فالمتجر الجديد يراسل عن لحظة واحدة حتى يطلب صاحبها المزيد. والحالة التي ليست واحدة من الست ليست صامتة: يكتب البلجن صف تجاوز واحدًا يسمّي الطلب والحالة، فيرى التاجر أن الحدث وصل وأنه لم يُرسل.

ونص الرسالة نصك أنت، وفيه تسعة متغيرات: اسم العميل، ورقم الطلب، وإجمالي الطلب بعملته، واسم المتجر، وتاريخ الطلب، ورابط الطلب، وعدد الأصناف، وطريقة الدفع، وحالة الطلب. والمتغير الذي لا قيمة له يأخذ معه النص الذي قبله، فلا يستلم أحد "Total: .". ونص لكل لحظة ولكل لغة في تبويب Templates، ويختار البلجن لغة الطلب، ثم اللغة نفسها بلا منطقتها، ثم أول صندوق غير فارغ، ثم الرسالة المفردة في تبويب Plugin.

وطريقتان للاتصال. **Direct API** يرسل بتوكن حسابك والجهاز، والإرسال يُحسب مُرسلًا فقط عندما تجيب الخدمة بـ `success: true`. و**HookURL** يرسل إلى ويبهوك داخلي أنشأته، ولا يحمل توكنًا على الموقع أصلًا، ويقرأ ردّ مستقبلك عبر قائمة أشكال موثّقة؛ و200 لا يقول جسمها هل خرجت رسالة تُسجَّل فشلًا لا نجاحًا.

وسجل رسائل للقراءة فقط يعرض اللحظة والطلب والمستلم والحالة وكود HTTP والنص بالضبط وسبب تجاوز الإرسال وردّ الخدمة الخام وقد أُزيل منه كل سر. ويُفتح للمستخدمين الممتازين فقط.

ولا يُرسل شيء مرتين: لطلب واحد ولحظة واحدة ورقم واحد يُكتب الصف الأول وتُرفض المحاولة التالية، إلا بعد فشل مؤكد (4xx أو 5xx أو لا جواب)، فتُسمح إعادة المحاولة لأن المحاولة السابقة لم تصل ببرهان.

وزر اختبار يرسل رسالة حقيقية واحدة بالنقل المختار ويعرض ردّ الخدمة. وتبويب ذكاء اصطناعي اختياري يكتب مسودة بمفتاحك من Google Gemini ولا يرسل ولا يحفظ.

والإضافة تقرأ أحداث الطلبات ولا تغيّر طلبًا ولا سعرًا ولا حالة ولا بيانات عميل. والحزمة تحمل ملف تحديث خاصًا بها، فتصل الإصدارات الجديدة حيث تصل تحديثات أي امتداد جوملا آخر.

المتطلبات: جوملا 6.x (تم الاختبار على 6.2.2)، وJ2Commerce 6.x (تم الاختبار على 6.7.0)، و PHP 8.1 أو أحدث، وحساب Whats360 بتوكن وجهاز (أو ويبهوك داخلي).
```

### نقاط المزايا

```text
* ست لحظات للطلب بمفتاح لكل واحدة، مربوطة بأنواع حالات J2Commerce خلفها
* قالبك أنت بتسعة متغيرات، ونص لكل لحظة ولكل لغة
* طريقتان للاتصال: Direct API (توكن وجهاز) أو HookURL، ولا يحفظ توكنًا على الموقع
* فحص موثّق للرد في الوضعين: الإرسال يُحسب مُرسلًا فقط عندما يقول الرد ذلك
* سجل للقراءة فقط بكود HTTP والنص بالضبط وسبب كل تجاوز وردّ الخدمة الخام منظّفًا من كل سر
* حماية من التكرار لكل طلب ولحظة ورقم، وإعادة المحاولة مسموحة بعد فشل مؤكد فقط
* صف تجاوز يسمّي الحالة عندما ينتقل الطلب إلى حالة ليست واحدة من الست
* زر اختبار يرسل رسالة حقيقية واحدة ويعرض الرد كما جاء
* تبويب مسودات ذكاء اصطناعي بمفتاحك من Google Gemini؛ لا يرسل ولا يحفظ
* ملف تحديث خاص بالحزمة، فتعرض جوملا الإصدارات الجديدة
* جوملا 6 وحدها، مبني ومختبَر على 6.2.2 مع J2Commerce 6.7.0
* رخصة GPL-2.0-or-later، مجانية
```

### بيانات صفحة الدليل

| الحقل | القيمة |
|---|---|
| اسم الامتداد | Whats360 Order Alerts for J2Commerce |
| العنصر | `pkg_whats360_j2c_alerts` |
| الإصدار | 1.0.1 |
| جوملا | 6 |
| PHP | 8.1 أو أحدث |
| المتجر | J2Commerce 6.x (تم الاختبار على 6.7.0) |
| الرخصة | GNU GPL الإصدار 2 أو أحدث |
| صفحة JED | 18375 — قيد المراجعة |
| الدعم | https://whats360.live/user/tickets |
