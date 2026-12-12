# مطالعهٔ تطبیقی Notification center

این مطالعه به یک پرسش جواب می‌دهد: در پلتفرم‌های دادهٔ مشابه، کار «تصمیم دربارهٔ هشدار» و کار «رساندن پیام به آدم‌ها» چطور بین اجزا تقسیم شده است، و لایهٔ مشترک رساندن چه کارهایی می‌کند. همهٔ گزاره‌ها از مستندات رسمی محصول‌ها در ۱۲ دسامبر ۲۰۲۶ خوانده شده‌اند. هر جا چیزی در صفحه‌های خوانده‌شده نبود، همان‌طور نوشته شده و به معنای نبودنش در محصول نیست.

## پلتفرم‌های داده

| محصول | چه کسی تصمیم می‌گیرد چه چیزی به چه کسی برسد | لایهٔ مشترک رساندن چیست و چه می‌کند | چه مؤلفه‌هایی از لایهٔ مشترک استفاده می‌کنند |
| --- | --- | --- | --- |
| Palantir Foundry | هر قابلیت خودش. در Automate گیرنده‌ها روی خود خودکارسازی تعریف می‌شوند، ثابت یا برگرفته از داده. در Data Health هر کاربر خودش «ناظر» یک بررسی می‌شود. در Monitoring views اشتراک‌ها روی خود نما مدیریت می‌شوند. | Foundry Notifications: اعلان درون‌پلتفرمی و ایمیل، صندوقی که کاربر همهٔ اعلان‌هایش را در آن می‌بیند، و تنظیمات هر کاربر که برای هر دسته اعلان انتخاب می‌کند ایمیل بگیرد، درون‌پلتفرمی بگیرد یا هیچ‌کدام. | Actions، Automate، Data Health، Monitoring views، Recipes و چند قابلیت دیگر. |
| Snowflake | هشدار سه بخش دارد: شرط، زمان‌بندی و اقدام. اقدام یک دستور SQL است و گیرنده داخل همان دستور یا در «یکپارچگی اعلان» می‌آید. هشدار ویژگی جدایی به نام گیرنده ندارد. | «یکپارچگی اعلان» به‌همراه رویهٔ ارسال: یک فراخوانی می‌تواند همزمان به ایمیل، وب‌هوک و صف پیام بفرستد. سابقهٔ مشترک تحویل (وضعیت هر ارسال و تلاش دوباره برای ارسال‌های ناموفق) تا ۱۴ روز نگه داشته می‌شود. ایمیل فقط به کاربران همان حساب با نشانی تأییدشده می‌رود. | هشدارها، خطای وظیفه‌های زمان‌بندی‌شده، خطای Snowpipe، بودجه‌ها و کیفیت داده. |
| Databricks | نویسندهٔ هشدار روی خود هشدار مشخص می‌کند کدام کاربران یا کدام «مقصد اعلان» خبردار شوند، و قالب پیام و فاصلهٔ تکرار اعلان را هم همان‌جا می‌گذارد. | «مقصد اعلان» که مدیر فضای کاری می‌سازد (ایمیل، Slack، Teams، PagerDuty، وب‌هوک) و بعد برای همهٔ کاربران در دسترس است. شکل پیام را سرویس فرستنده تعیین می‌کند، نه لایهٔ مشترک. | هشدارهای SQL، اعلان‌های Jobs، هشدارهای کیفیت داده و درخواست‌های دسترسی. |
| Microsoft Azure Monitor | قاعدهٔ هشدار فقط دامنه، سیگنال و شرط دارد و به یک یا چند «گروه اقدام» ارجاع می‌دهد. «قاعده‌های پردازش هشدار» جدا از قاعده‌ها، هشدارهای برقرارشده را خاموش می‌کنند یا گروه اقدام به آن‌ها اضافه می‌کنند. | «گروه اقدام»: فهرست قابل استفادهٔ دوبارهٔ گیرنده‌ها و اقدام‌ها (ایمیل، پیامک، تماس صوتی، وب‌هوک و مانند آن). | Azure Monitor، Azure Service Health و Azure Advisor. |
| Microsoft Fabric Activator | همه‌چیز روی خود قاعده است: شرط، نوع اقدام، گیرنده‌ها و متن پیام. | در صفحه‌های خوانده‌شده لایهٔ مشترکی پیدا نشد. سقف تعداد پیام روی خود Activator است، مثلاً ۳۰ ایمیل در ساعت برای هر قاعده و هر گیرنده. | پیدا نشد. |

## چه چیزهایی سمت قابلیت هشدار می‌مانند

در محصول‌هایی که لایهٔ مشترک دارند، این کارها در لایهٔ مشترک نیستند و در خود قابلیت هشدار پیاده شده‌اند.

| کار | نمونه |
| --- | --- |
| خاموش‌کردن و به‌تعویق‌انداختن هشدار | Foundry Automate خاموش‌کردن، توقف و تاریخ انقضا دارد. در Monitoring views می‌شود یک هشدار یا کل یک قاعده را با ذکر دلیل و مدت به تعویق انداخت. در Azure این کار با قاعده‌های پردازش هشدار است. در Grafana با Silence و Mute timing. |
| تاریخچهٔ هشدار | Foundry Automate تاریخچه را شش ماه نگه می‌دارد و هر کاربر فقط می‌بیند خودکارسازی برای خودش فعال شده یا نه. Snowflake سابقهٔ اجرای هشدار را جدا از سابقهٔ تحویل اعلان دارد. Databricks تاریخچهٔ ارزیابی هر هشدار را نشان می‌دهد. |
| گروه‌بندی | در Foundry Automate می‌شود تعیین کرد برای همهٔ اشیای فعال‌شده یک اعلان برود یا برای هر کدام یکی. در Grafana گروه‌بندی و زمان‌بندی در سیاست‌های اعلان است. |
| شدت | Data Health دو سطح دارد و Monitoring views سه سطح. هر کاربر انتخاب می‌کند از چه شدتی خبردار شود. |
| بررسی دسترسی گیرنده به داده | Foundry Automate: «اعلان با دسترسی‌های خود هر گیرنده ارزیابی می‌شود.» گیرنده‌ای که به شیء فعال‌کننده دسترسی ندارد نه رویداد را می‌بیند و نه اعلان می‌گیرد. در Monitoring views برای گرفتن هشدار باید به منبع و به خود نما دسترسی خواندن داشت. |

## تنظیم روی قاعده یا جدا از قاعده

| محصول | روی خود قاعده | جدا از قاعده |
| --- | --- | --- |
| Grafana Alerting | دو راه: نویسنده یک «نقطهٔ تماس» موجود را روی قاعده انتخاب می‌کند و می‌تواند گروه‌بندی و زمان‌بندی را هم همان‌جا بگذارد، یا قاعده را به سیاست‌های مرکزی می‌سپارد. | نقطه‌های تماس، قالب‌های پیام، درخت سیاست‌ها و Mute timing اشیای مشترک‌اند و مجوز ویرایششان از مجوز ویرایش قاعده جداست. |
| Grafana OnCall | مدیر تعیین می‌کند چه زمانی و کدام کاربران خبردار شوند (مسیرها و زنجیره‌های ارجاع). | هر کاربر «قاعده‌های اعلان» شخصی خودش را دارد که تعیین می‌کند از چه راهی خبردار شود. کاربران از Grafana می‌آیند، نه از OnCall. |
| Azure Monitor | شرط و ارجاع به گروه اقدام. | گروه اقدام و قاعده‌های پردازش هشدار. |
| Fabric Activator | همه‌چیز. | فقط «اقدام سفارشی» که یک بار ساخته و در چند قاعده انتخاب می‌شود. |

## برداشت

این بخش برداشت نویسنده از شواهد بالاست، نه گزارهٔ مستند.

در هیچ‌کدام از محصول‌های خوانده‌شده لایهٔ مشترک تصمیم نمی‌گیرد چه چیزی اعلان شود. این با تصویر مدیر محصول می‌خواند: مؤلفه‌ها می‌گویند «این را به این‌ها برسان». تفاوت محصول‌ها در این است که لایهٔ مشترک، غیر از خود ارسال، چه چیزهای دیگری را نگه می‌دارد. پنج چیز در شواهد دیده می‌شود:

1. **تعریف کانال‌ها و مقصدها، یک بار برای همه.** اتصال به ایمیل، پیام‌رسان یا وب‌هوک یک بار ساخته می‌شود و همهٔ مؤلفه‌ها از آن استفاده می‌کنند (Snowflake، Databricks، Azure، Grafana).
2. **تنظیمات هر کاربر.** کاربر یک جا می‌گوید هر دسته اعلان را از چه راهی می‌خواهد (Foundry، Novu، Grafana OnCall).
3. **صندوق اعلان درون‌پلتفرمی.** یک جا برای دیدن همهٔ اعلان‌ها، از هر مؤلفه‌ای که آمده باشند (Foundry، Novu).
4. **سابقهٔ مشترک تحویل.** اینکه هر پیام رسید یا نه و چند بار تلاش شد (Snowflake).
5. **قاعده‌های مشترک دربارهٔ گیرنده.** مثل تأیید نشانی و محدودیت به کاربران داخلی (Snowflake).

یک تفاوت طراحی هم هست که برای ما تصمیم می‌خواهد. در Azure فهرست گیرنده‌ها در خود لایهٔ مشترک نگه داشته می‌شود (گروه اقدام) و قاعده فقط به آن ارجاع می‌دهد. در Foundry و Novu فرستنده هر بار گیرنده‌ها را همراه پیام می‌فرستد. مدیر محصول گفته است گیرنده‌های هشدار در گذرگاه تعریف می‌شوند، که به الگوی دوم نزدیک است.

## محدودیت‌های این مطالعه

برای Palantir صفحهٔ مستقلی که خود سرویس اعلان را توضیح دهد پیدا نشد و آنچه دربارهٔ آن نوشته شده از صفحه‌های قابلیت‌های دیگر برداشت شده است. راهی برای اینکه برنامهٔ سفارشی مستقیم اعلان بفرستد هم پیدا نشد. در Snowflake و Databricks صندوق اعلان درون‌محصولی و تنظیمات هر کاربر پیدا نشد. جملهٔ صریحی که بگوید «قابلیت تصمیم می‌گیرد و لایهٔ مشترک می‌رساند» در هیچ محصولی نبود و این تقسیم از ساختار مستندات برداشت شده است. برای Fabric وجود یا نبود یک مرکز اعلان پلتفرمی مشخص نشد. مستندات Azure و Fabric و Grafana از مخزن مستندات روی GitHub خوانده شد.

## منابع

**Palantir Foundry:** [Automate، اعلان](https://palantir.com/docs/foundry/automate/effect-notification/) · [Automate، تنظیمات اعلان کاربر](https://palantir.com/docs/foundry/automate/notification-settings/) · [Automate، خاموش‌کردن و توقف](https://palantir.com/docs/foundry/automate/muting-pausing-expiration/) · [Automate، تاریخچه](https://palantir.com/docs/foundry/automate/history/) · [Automate، دسترسی‌ها](https://palantir.com/docs/foundry/automate/permissions/) · [Actions، اعلان](https://palantir.com/docs/foundry/action-types/notifications/) · [Data Health، اعلان](https://palantir.com/docs/foundry/health-checks/notifications/) · [Data Health، ناظر شدن](https://palantir.com/docs/foundry/data-health/watching-checks/) · [Monitoring views](https://palantir.com/docs/foundry/maintaining-pipelines/monitoring-views-intro/) · [Monitoring views، سامانه‌های بیرونی](https://palantir.com/docs/foundry/monitoring-views/external-systems/) · [Recipes، اعلان](https://palantir.com/docs/foundry/recipes/configure-notifications/)

**Snowflake:** [هشدارها](https://docs.snowflake.com/en/user-guide/alerts) · [سابقهٔ هشدار](https://docs.snowflake.com/en/sql-reference/functions/alert_history) · [اعلان‌ها](https://docs.snowflake.com/en/user-guide/notifications/about-notifications) · [ارسال اعلان](https://docs.snowflake.com/en/user-guide/notifications/snowflake-notifications) · [اعلان ایمیلی](https://docs.snowflake.com/en/user-guide/notifications/email-notifications) · [سابقهٔ اعلان](https://docs.snowflake.com/en/sql-reference/functions/notification_history) · [خطای وظیفه‌ها](https://docs.snowflake.com/en/user-guide/tasks-errors) · [بودجه‌ها](https://docs.snowflake.com/en/user-guide/budgets/notifications) · [کیفیت داده](https://docs.snowflake.com/en/user-guide/data-quality-notifications)

**Databricks:** [هشدارهای SQL](https://docs.databricks.com/sql/user/alerts/index) · [ساخت هشدار](https://docs.databricks.com/sql/user/alerts/create) · [مقصدهای اعلان](https://docs.databricks.com/admin/workspace-settings/notification-destinations) · [اعلان‌های Jobs](https://docs.databricks.com/jobs/notifications) · [هشدار کیفیت داده](https://docs.databricks.com/data-governance/unity-catalog/data-quality-monitoring/anomaly-detection/alerts)

**Azure Monitor:** [نمای کلی هشدارها](https://github.com/MicrosoftDocs/azure-monitor-docs/blob/main/articles/azure-monitor/alerts/alerts-overview.md) · [گروه اقدام](https://github.com/MicrosoftDocs/azure-monitor-docs/blob/main/articles/azure-monitor/alerts/action-groups.md) · [قاعده‌های پردازش هشدار](https://github.com/MicrosoftDocs/azure-monitor-docs/blob/main/articles/azure-monitor/alerts/alerts-processing-rules.md)

**Fabric Activator:** [ساخت قاعده](https://github.com/MicrosoftDocs/fabric-docs/blob/main/docs/real-time-intelligence/data-activator/activator-create-activators.md) · [محدودیت‌ها](https://github.com/MicrosoftDocs/fabric-docs/blob/main/docs/real-time-intelligence/data-activator/activator-limitations.md) · [اقدام سفارشی](https://github.com/MicrosoftDocs/fabric-docs/blob/main/docs/real-time-intelligence/data-activator/activator-trigger-power-automate-flows.md)

**Grafana:** [اعلان‌ها](https://github.com/grafana/grafana/blob/main/docs/sources/alerting/fundamentals/notifications/_index.md) · [ساخت قاعده](https://github.com/grafana/grafana/blob/main/docs/sources/alerting/alerting-rules/create-grafana-managed-rule.md) · [پیکربندی اعلان](https://github.com/grafana/grafana/blob/main/docs/sources/alerting/configure-notifications/_index.md) · [مجوزها](https://github.com/grafana/grafana/blob/main/docs/sources/alerting/set-up/configure-rbac/_index.md) · [OnCall، شروع](https://github.com/grafana/oncall/blob/main/docs/sources/set-up/get-started/index.md) · [OnCall، اعلان](https://github.com/grafana/oncall/blob/main/docs/sources/manage/notify/_index.md)

Novu در [مطالعهٔ تطبیقی گذرگاه هشدار](../Alerting%20gateway/market-research.md) آمده است.
