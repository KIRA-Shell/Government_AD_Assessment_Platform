# Government Active Directory Security Assessment Platform

## 📌 نبذة عن المشروع (Project Overview)
هذا المشروع عبارة عن منصة تقييم أمنية متقدمة (Security Assessment Platform) مخصصة لبيئات **Active Directory**. تم تصميم المنصة لتعمل كـ "مدقق آلي استباقي" يقوم بجمع ملايين العلاقات والصلاحيات داخل الشبكة، ثم يحللها باستخدام خوارزميات متقدمة وقواعد بيانات علاقية (**Graph Database**) لاكتشاف مسارات الهجوم (Attack Paths) ونقاط الضعف المعقدة. 

الهدف الأساسي هو مساعدة الجهات الحكومية، الجامعات، والشركات الكبرى على ترقيع الثغرات قبل أن يتم استغلالها من قبل المهاجمين (Red Teams & Threat Actors)، مع تقديم حلول إصلاح مدعومة بالذكاء الاصطناعي (**AI-Powered Remediation**).

## 🚀 المميزات الرئيسية (Key Features)
* **Data Ingestion:** جمع آمن وسريع لبيانات Active Directory دون الحاجة لصلاحيات Domain Admin في بعض السيناريوهات (باستخدام أداة Agent مبرمجة بـ Go).
* **Graph-Based Analysis:** تحليل العلاقات المعقدة بين الـ Users, Groups, Computers و GPOs باستخدام **Neo4j**.
* **AI Remediation:** اقتراح أكواد وخطوات إصلاح دقيقة (Mitigation Steps) لكل ثغرة باستخدام نموذج ذكاء اصطناعي محلي (Local LLM).
* **Compliance Reporting:** إصدار تقارير احترافية (PDF) تناسب الإدارة العليا وتتوافق مع معايير الأمن السيبراني.
* **Offline Capable:** النظام يعمل بالكامل كـ **Native Desktop App** دون الحاجة للاتصال بالإنترنت، لضمان سرية بيانات الجهات الحساسة.

## 🏗️ البنية المعمارية (Architecture)
تم بناء هذا النظام باستخدام مبادئ **Clean Architecture** لضمان قابلية التوسع والصيانة، مع استخدام نمط **MVVM** في طبقة واجهة المستخدم.
* **Agent / Collector:** Go (Golang)
* **Backend Engine:** Python
* **Frontend UI:** PySide6 (Qt for Python)
* **Database:** Neo4j (Graph DB)

## 📁 هيكل المشروع (Project Structure)
يحتوي مساحة العمل على المجلدات التالية:
* `01_Project_Management/`: ملفات إدارة المشروع (Agile Sprints, Roles).
* `02_Academic_Documentation/`: الوثائق الأكاديمية الخاصة بمتطلبات مشروع التخرج.
* `03_Research_and_Resources/`: المراجع، تحليل المنافسين، ومفاهيم الشبكات والثغرات.
* `04_Requirements_SRS/`: وثيقة متطلبات البرمجيات (SRS) الشاملة.
* `05_System_Design/`: التصميم المعماري، UML، وتصميم قواعد البيانات.
* `06_Implementation_Code/`: الكود المصدري مقسم إلى وحدات (Agent, Backend, Frontend, AI).
* `07_Testing_and_Lab/`: بيئة اختبار الاختراق الوهمية (Red Team Lab).
* `08_Deployment_and_DevOps/`: ملفات التجهيز، النشر، ودليل التثبيت.
* `09_Project_Assets/`: الأصول البصرية (Logos, Icons).
* `10_Final_Deliverables/`: المخرجات النهائية (التقرير النهائي والعرض التقديمي).

## 👥 فريق العمل (The Team)
فريق مكون من 5 مهندسي أمن سيبراني (Cybersecurity Engineers) يعملون بتكامل لتغطية كافة جوانب المشروع بدءاً من تحليل النظم (System Analysis) وصولاً إلى اختبارات الاختراق (Penetration Testing) وتطوير البرمجيات (Software Development).

---
*هذا المشروع تم إعداده كمشروع تخرج جامعي، وتم تصميمه وبناؤه ليكون قابلاً للتطوير لاحقاً إلى منتج تجاري احترافي (Commercial Product).*