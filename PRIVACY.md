[English](#sphera-privacy-policy) · [Français](#politique-de-confidentialité-de-sphera) · [العربية](#arabic)

# SPHERA privacy policy

*Last updated: 2026-11-30*

## Who we are

This policy explains what the SPHERA Android app does with your information. SPHERA is developed and published by an independent developer ("we"), who is responsible for the processing described here.

Official contact for support, questions and requests about your data: sphera.support.official@gmail.com.

## In short

- SPHERA works offline. What you enter stays on your phone unless you choose to use the optional SPHERA cloud account or the optional AI assistant, or you make a backup file yourself.
- No advertising, no analytics, no tracking. We never sell your data and do not use it to profile you.
- You can delete everything: your data in the app, and your cloud account with all its data from inside the app.

## Data kept on your phone

- Local login: a username, an email address or phone number, your age, and a salted, stretched hash of your password (never the password itself). It is used only to open SPHERA on this phone.
- Your records: Google accounts (email address, grade, boxes per game), gaming accounts (Account ID, name, purchase and sale price, status, notes, photos), games, tournaments, goals, tags, achievements, activity history, and your profile name, email and photo.
- Settings: theme, language, currency, notifications.
- App Lock: your PIN is stored only as a salted hash in Android's secure storage. Fingerprint and face unlock are handled by Android: SPHERA never receives them.

Android's automatic backup to Google Drive and phone-to-phone transfer are switched off for SPHERA. We have no access to the data on your phone.

## Optional SPHERA cloud account

If you create a cloud account, we process:

- your email address and password (the password is stored by our provider as a secure hash);
- after you confirm your email address: a copy of your records and photos listed above, to keep them in sync between your phones. The local login, App Lock, the AI key, the assistant conversation and device settings (theme, language, notifications) are never sent.

Purpose: your account, and syncing and keeping your data across devices, which is the service you ask for.

Provider: Supabase (login, database and file storage), with servers in the European Union (Frankfurt, Germany). Connections are encrypted (HTTPS), and each account can only read its own data.

Account emails (confirmation, password reset, email change) are sent through Brevo (European Union): your email address and the message pass through Brevo.

To stay within free service limits, each account has limits (for example 200 photos). Items over a limit stay on your phone only, and the app tells you.

Our providers keep technical logs (such as IP address, time and request) for security, for a limited time, under their own policies.

## Security check (CAPTCHA)

When it is switched on, the cloud sign-up, sign-in and password reset forms use Cloudflare Turnstile to tell people from bots. Cloudflare processes technical signals from your device and browser for this. We only receive a one-time pass or fail token.

## Optional AI assistant

The assistant answers offline by default. AI mode is off until you turn it on with your own Anthropic API key. Then your question and a summary of your statistics (game names, counts, totals, prices) are sent to Anthropic (United States) to write the answer. Email addresses, Account IDs and notes are never sent. Your key is kept only in Android's secure storage on your phone. Anthropic's terms apply to the use of your key.

## Other connections

- Exchange rates: when you update the rates, SPHERA downloads them from open.er-api.com (ExchangeRate-API). No personal data is sent.
- App updates: SPHERA asks our Supabase database whether a newer version exists (it sends only the installed build number) and downloads updates from GitHub (owned by Microsoft, United States). Installing always needs your confirmation in Android's own dialog.
- Notifications are created on your phone; no server is involved.

Like any internet connection, these services see your IP address.

## Backup files

A backup file is created only when you choose Save in Settings > Backup. It contains your records (including email addresses and Account IDs) and is not encrypted. You choose where it is stored; we never receive it.

## Sharing

We do not sell or rent your data. It is shared only with the providers named above, which act on our behalf to run the service, or when the law requires it.

## International transfers

Supabase (our servers) and Brevo process data in the European Union. GitHub, Cloudflare and Anthropic are based in the United States and use their own safeguards for international transfers.

## How long we keep data

- On your phone: until you delete it or uninstall SPHERA.
- In the cloud: until you delete your account (Settings > Cloud account & sync > Delete account). This removes your data and photos at once. The cloud keeps only the newest 5,000 activity entries per account.
- Accounts never confirmed and provider logs are kept only as long as needed, and can be deleted on request.

## Your rights

Depending on where you live (for example the GDPR in the European Union, or Law 09-08 in Morocco), you can access, correct, export or delete your data, object to its use, and withdraw your consent at any time.

- In the app: edit or delete your records, make a backup file (export), delete your cloud account, turn off AI mode.
- Otherwise: contact us at sphera.support.official@gmail.com.

You can also complain to your data protection authority (for example the CNDP in Morocco, or your national authority in the EU).

## Children

SPHERA is not intended for children under 13, and sign-up asks for an age of at least 13. If you believe a child has given us data, contact us and we will delete it.

## Changes

We will update this policy when the app changes what it stores or sends. The date at the top shows the current version. Important changes will be announced in the app or on the website.


---

# Politique de confidentialité de SPHERA

*Dernière mise à jour : 2026-11-30*

## Qui sommes-nous

Cette politique explique ce que l'application Android SPHERA fait de vos informations. SPHERA est développée et publiée par un développeur indépendant (« nous »), responsable des traitements décrits ici.

Contact officiel pour l'assistance, les questions et les demandes concernant vos données : sphera.support.official@gmail.com.

## En bref

- SPHERA fonctionne hors ligne. Ce que vous saisissez reste sur votre téléphone, sauf si vous choisissez d'utiliser le compte cloud SPHERA ou l'assistant IA (tous deux facultatifs), ou si vous créez vous-même un fichier de sauvegarde.
- Pas de publicité, pas de statistiques d'audience, pas de pistage. Nous ne vendons jamais vos données et ne les utilisons pas pour établir votre profil.
- Vous pouvez tout supprimer : vos données dans l'application, et votre compte cloud avec toutes ses données depuis l'application.

## Données conservées sur votre téléphone

- Connexion locale : un nom d'utilisateur, une adresse e-mail ou un numéro de téléphone, votre âge, et une empreinte salée et renforcée de votre mot de passe (jamais le mot de passe lui-même). Elle sert uniquement à ouvrir SPHERA sur ce téléphone.
- Vos données : comptes Google (adresse e-mail, grade, boîtes par jeu), comptes de jeu (Account ID, nom, prix d'achat et de vente, statut, notes, photos), jeux, tournois, objectifs, étiquettes, succès, historique d'activité, ainsi que le nom, l'e-mail et la photo de votre profil.
- Réglages : thème, langue, devise, notifications.
- Verrouillage de l'application : votre code PIN est conservé uniquement sous forme d'empreinte salée dans le stockage sécurisé d'Android. L'empreinte digitale et la reconnaissance faciale sont gérées par Android : SPHERA ne les reçoit jamais.

La sauvegarde automatique d'Android sur Google Drive et le transfert d'un téléphone à l'autre sont désactivés pour SPHERA. Nous n'avons aucun accès aux données de votre téléphone.

## Compte cloud SPHERA (facultatif)

Si vous créez un compte cloud, nous traitons :

- votre adresse e-mail et votre mot de passe (conservé par notre prestataire sous forme d'empreinte sécurisée) ;
- après confirmation de votre adresse e-mail : une copie de vos données et photos décrites ci-dessus, pour les synchroniser entre vos téléphones. La connexion locale, le verrouillage, la clé IA, la conversation avec l'assistant et les réglages de l'appareil (thème, langue, notifications) ne sont jamais envoyés.

Finalité : votre compte, ainsi que la synchronisation et la conservation de vos données entre vos appareils, c'est-à-dire le service que vous demandez.

Prestataire : Supabase (connexion, base de données et stockage de fichiers), avec des serveurs dans l'Union européenne (Francfort, Allemagne). Les connexions sont chiffrées (HTTPS) et chaque compte ne peut lire que ses propres données.

Les e-mails du compte (confirmation, réinitialisation du mot de passe, changement d'e-mail) sont envoyés via Brevo (Union européenne) : votre adresse e-mail et le message transitent par Brevo.

Pour rester dans les limites des services gratuits, chaque compte a des limites (par exemple 200 photos). Les éléments au-delà restent uniquement sur votre téléphone, et l'application vous le signale.

Nos prestataires conservent des journaux techniques (adresse IP, heure, requête) pour la sécurité, pendant une durée limitée, selon leurs propres politiques.

## Vérification de sécurité (CAPTCHA)

Lorsqu'elle est activée, les formulaires d'inscription, de connexion et de réinitialisation du compte cloud utilisent Cloudflare Turnstile pour distinguer les personnes des robots. Cloudflare traite pour cela des signaux techniques de votre appareil et de votre navigateur. Nous recevons seulement un jeton à usage unique (réussite ou échec).

## Assistant IA (facultatif)

Par défaut, l'assistant répond hors ligne. Le mode IA reste désactivé jusqu'à ce que vous l'activiez avec votre propre clé API Anthropic. Votre question et un résumé de vos statistiques (noms de jeux, nombres, totaux, prix) sont alors envoyés à Anthropic (États-Unis) pour rédiger la réponse. Les adresses e-mail, les Account ID et les notes ne sont jamais envoyés. Votre clé est conservée uniquement dans le stockage sécurisé d'Android sur votre téléphone. Les conditions d'Anthropic s'appliquent à l'utilisation de votre clé.

## Autres connexions

- Taux de change : lorsque vous mettez à jour les taux, SPHERA les télécharge depuis open.er-api.com (ExchangeRate-API). Aucune donnée personnelle n'est envoyée.
- Mises à jour de l'application : SPHERA demande à notre base Supabase si une version plus récente existe (seul le numéro de version installé est envoyé) et télécharge les mises à jour depuis GitHub (propriété de Microsoft, États-Unis). L'installation demande toujours votre confirmation dans la fenêtre d'Android.
- Les notifications sont créées sur votre téléphone ; aucun serveur n'intervient.

Comme pour toute connexion Internet, ces services voient votre adresse IP.

## Fichiers de sauvegarde

Un fichier de sauvegarde n'est créé que lorsque vous choisissez Enregistrer dans Réglages > Sauvegarde. Il contient vos données (y compris les adresses e-mail et les Account ID) et n'est pas chiffré. Vous choisissez où il est enregistré ; nous ne le recevons jamais.

## Partage

Nous ne vendons ni ne louons vos données. Elles ne sont partagées qu'avec les prestataires cités ci-dessus, qui agissent pour notre compte afin de faire fonctionner le service, ou lorsque la loi l'exige.

## Transferts internationaux

Supabase (nos serveurs) et Brevo traitent les données dans l'Union européenne. GitHub, Cloudflare et Anthropic sont établis aux États-Unis et appliquent leurs propres garanties pour les transferts internationaux.

## Durée de conservation

- Sur votre téléphone : jusqu'à ce que vous les supprimiez ou désinstalliez SPHERA.
- Dans le cloud : jusqu'à la suppression de votre compte (Réglages > Compte cloud et synchronisation > Supprimer le compte), qui efface immédiatement vos données et photos. Le cloud ne conserve que les 5 000 entrées d'activité les plus récentes par compte.
- Les comptes jamais confirmés et les journaux des prestataires ne sont conservés que le temps nécessaire et peuvent être supprimés sur demande.

## Vos droits

Selon l'endroit où vous vivez (par exemple le RGPD dans l'Union européenne, ou la loi 09-08 au Maroc), vous pouvez accéder à vos données, les corriger, les exporter ou les supprimer, vous opposer à leur utilisation et retirer votre consentement à tout moment.

- Dans l'application : modifier ou supprimer vos données, créer un fichier de sauvegarde (export), supprimer votre compte cloud, désactiver le mode IA.
- Sinon : écrivez-nous à sphera.support.official@gmail.com.

Vous pouvez aussi déposer une réclamation auprès de l'autorité de protection des données (par exemple la CNDP au Maroc, ou l'autorité nationale de votre pays dans l'UE).

## Enfants

SPHERA n'est pas destinée aux enfants de moins de 13 ans, et l'inscription demande un âge d'au moins 13 ans. Si vous pensez qu'un enfant nous a transmis des données, contactez-nous et nous les supprimerons.

## Modifications

Nous mettrons cette politique à jour lorsque l'application changera ce qu'elle conserve ou envoie. La date en haut indique la version en vigueur. Les changements importants seront annoncés dans l'application ou sur le site.


---

<a id="arabic"></a>

<div dir="rtl">

# سياسة الخصوصية لتطبيق SPHERA

*آخر تحديث: 2026-11-30*

## من نحن

توضّح هذه السياسة ما يفعله تطبيق SPHERA على أندرويد بمعلوماتك. يطوّر SPHERA وينشره مطوّر مستقل («نحن»)، وهو المسؤول عن المعالجة الموصوفة هنا.

جهة الاتصال الرسمية للدعم والأسئلة والطلبات المتعلقة ببياناتك: sphera.support.official@gmail.com.

## باختصار

- يعمل SPHERA دون اتصال بالإنترنت. ما تُدخله يبقى على هاتفك، إلا إذا اخترت استخدام حساب SPHERA السحابي أو مساعد الذكاء الاصطناعي (وكلاهما اختياري)، أو أنشأت بنفسك ملف نسخة احتياطية.
- لا إعلانات، ولا تحليلات استخدام، ولا تتبّع. لا نبيع بياناتك أبدًا ولا نستخدمها لتكوين ملف عنك.
- يمكنك حذف كل شيء: بياناتك داخل التطبيق، وحسابك السحابي مع جميع بياناته من داخل التطبيق.

## البيانات المحفوظة على هاتفك

- تسجيل الدخول المحلي: اسم مستخدم، وبريد إلكتروني أو رقم هاتف، وعمرك، وبصمة مشفّرة مملّحة ومعزّزة لكلمة المرور (وليس كلمة المرور نفسها أبدًا). يُستخدم فقط لفتح SPHERA على هذا الهاتف.
- سجلاتك: حسابات Google (البريد الإلكتروني، الدرجة، الصناديق لكل لعبة)، وحسابات الألعاب (Account ID، الاسم، سعر الشراء والبيع، الحالة، الملاحظات، الصور)، والألعاب، والبطولات، والأهداف، والوسوم، والإنجازات، وسجل النشاط، واسم ملفك الشخصي وبريده وصورته.
- الإعدادات: المظهر، اللغة، العملة، الإشعارات.
- قفل التطبيق: يُحفظ رمز PIN فقط كبصمة مشفّرة مملّحة في التخزين الآمن لأندرويد. يتولّى أندرويد بصمة الإصبع والتعرّف على الوجه: لا يتلقّاهما SPHERA أبدًا.

النسخ الاحتياطي التلقائي لأندرويد إلى Google Drive والنقل من هاتف إلى آخر معطّلان لـ SPHERA. لا يمكننا الوصول إلى البيانات الموجودة على هاتفك.

## حساب SPHERA السحابي (اختياري)

إذا أنشأت حسابًا سحابيًا، فإننا نعالج:

- بريدك الإلكتروني وكلمة المرور (يحفظها مزوّد الخدمة كبصمة مشفّرة آمنة)؛
- بعد تأكيد بريدك الإلكتروني: نسخة من سجلاتك وصورك المذكورة أعلاه، لمزامنتها بين هواتفك. لا يتم أبدًا إرسال تسجيل الدخول المحلي، ولا قفل التطبيق، ولا مفتاح الذكاء الاصطناعي، ولا محادثة المساعد، ولا إعدادات الجهاز (المظهر، اللغة، الإشعارات).

الغرض: حسابك، ومزامنة بياناتك وحفظها بين أجهزتك، وهي الخدمة التي تطلبها.

مزوّد الخدمة: Supabase (تسجيل الدخول وقاعدة البيانات وتخزين الملفات)، بخوادم داخل الاتحاد الأوروبي (فرانكفورت، ألمانيا). الاتصالات مشفّرة (HTTPS)، ولا يمكن لأي حساب قراءة إلا بياناته الخاصة.

تُرسل رسائل الحساب (التأكيد، إعادة تعيين كلمة المرور، تغيير البريد) عبر Brevo (الاتحاد الأوروبي): يمرّ بريدك الإلكتروني والرسالة عبر Brevo.

للبقاء ضمن حدود الخدمات المجانية، لكل حساب حدود (مثلًا 200 صورة). العناصر التي تتجاوز الحد تبقى على هاتفك فقط، ويخبرك التطبيق بذلك.

يحتفظ مزوّدو الخدمة بسجلات تقنية (مثل عنوان IP والوقت والطلب) لأغراض الأمان، لمدة محدودة، وفق سياساتهم الخاصة.

## التحقق الأمني (CAPTCHA)

عند تفعيله، تستخدم نماذج التسجيل وتسجيل الدخول وإعادة تعيين كلمة المرور في الحساب السحابي خدمة Cloudflare Turnstile للتمييز بين الأشخاص والروبوتات. تعالج Cloudflare لذلك إشارات تقنية من جهازك ومتصفحك. لا نتلقى سوى رمز لمرة واحدة (نجاح أو فشل).

## مساعد الذكاء الاصطناعي (اختياري)

يجيب المساعد دون اتصال بشكل افتراضي. يبقى وضع الذكاء الاصطناعي معطّلًا حتى تفعّله بمفتاح Anthropic API الخاص بك. عندها يُرسل سؤالك وملخّص لإحصائياتك (أسماء الألعاب، الأعداد، المجاميع، الأسعار) إلى Anthropic (الولايات المتحدة) لكتابة الإجابة. لا تُرسل أبدًا عناوين البريد الإلكتروني ولا Account ID ولا الملاحظات. يُحفظ مفتاحك فقط في التخزين الآمن لأندرويد على هاتفك. تسري شروط Anthropic على استخدام مفتاحك.

## اتصالات أخرى

- أسعار الصرف: عند تحديث الأسعار، ينزّلها SPHERA من open.er-api.com (ExchangeRate-API). لا تُرسل أي بيانات شخصية.
- تحديثات التطبيق: يسأل SPHERA قاعدة بيانات Supabase الخاصة بنا عن وجود إصدار أحدث (يُرسل رقم الإصدار المثبّت فقط)، وينزّل التحديثات من GitHub (المملوكة لشركة Microsoft، الولايات المتحدة). يتطلب التثبيت دائمًا تأكيدك في نافذة أندرويد.
- تُنشأ الإشعارات على هاتفك؛ لا يتدخل أي خادم.

كما في أي اتصال بالإنترنت، ترى هذه الخدمات عنوان IP الخاص بك.

## ملفات النسخ الاحتياطي

لا يُنشأ ملف النسخة الاحتياطية إلا عندما تختار «حفظ» في الإعدادات > النسخ الاحتياطي. يحتوي على سجلاتك (بما فيها عناوين البريد الإلكتروني وAccount ID) وهو غير مشفّر. أنت تختار مكان حفظه؛ ولا نتلقاه أبدًا.

## المشاركة

لا نبيع بياناتك ولا نؤجّرها. لا تتم مشاركتها إلا مع مزوّدي الخدمة المذكورين أعلاه، الذين يعملون نيابةً عنا لتشغيل الخدمة، أو عندما يفرض القانون ذلك.

## النقل الدولي للبيانات

تعالج Supabase (خوادمنا) وBrevo البيانات داخل الاتحاد الأوروبي. أما GitHub وCloudflare وAnthropic فمقرّها في الولايات المتحدة وتطبّق ضماناتها الخاصة لنقل البيانات دوليًا.

## مدة الاحتفاظ بالبيانات

- على هاتفك: إلى أن تحذفها أو تلغي تثبيت SPHERA.
- في السحابة: إلى أن تحذف حسابك (الإعدادات > الحساب السحابي والمزامنة > حذف الحساب)، ما يمحو بياناتك وصورك فورًا. تحتفظ السحابة فقط بأحدث 5000 إدخال نشاط لكل حساب.
- الحسابات غير المؤكدة وسجلات مزوّدي الخدمة تُحفظ فقط للمدة اللازمة، ويمكن حذفها عند الطلب.

## حقوقك

حسب مكان إقامتك (مثل اللائحة العامة لحماية البيانات في الاتحاد الأوروبي، أو القانون 09-08 في المغرب)، يمكنك الوصول إلى بياناتك وتصحيحها وتصديرها وحذفها، والاعتراض على استخدامها، وسحب موافقتك في أي وقت.

- داخل التطبيق: تعديل سجلاتك أو حذفها، وإنشاء ملف نسخة احتياطية (تصدير)، وحذف حسابك السحابي، وإيقاف وضع الذكاء الاصطناعي.
- خلاف ذلك: راسلنا على sphera.support.official@gmail.com.

يمكنك أيضًا تقديم شكوى إلى هيئة حماية البيانات (مثل اللجنة الوطنية لمراقبة حماية المعطيات ذات الطابع الشخصي CNDP في المغرب، أو الهيئة الوطنية في بلدك داخل الاتحاد الأوروبي).

## الأطفال

SPHERA غير موجّه للأطفال دون 13 عامًا، ويطلب التسجيل عمرًا لا يقل عن 13 عامًا. إذا كنت تعتقد أن طفلًا قدّم لنا بيانات، فتواصل معنا وسنحذفها.

## التغييرات

سنحدّث هذه السياسة عندما يغيّر التطبيق ما يحفظه أو يرسله. يشير التاريخ في الأعلى إلى الإصدار الحالي. سيُعلن عن التغييرات المهمة داخل التطبيق أو على الموقع.

</div>

