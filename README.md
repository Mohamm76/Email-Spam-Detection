 # 📧 مشروع تصنيف الرسائل العربية المزعجة (Arabic Email Spam Detection)

مشروع متكامل يستخدم تعلم الآلة لتصنيف النصوص العربية إلى رسائل مزعجة (Spam) أو عادية (Ham). تم إجراء تجارب مقارنة بين عدة نماذج للوصول لأفضل دقة ممكنة.

## 🚀 مميزات المشروع
* **دعم كامل للغة العربية:** تنظيف متقدم للنصوص، توحيد الحروف (Normalization)، وإزالة التشكيل والرموز.
* **هيكلية احترافية:** فصل الكود (GitHub) عن البيانات والنماذج الضخمة (Google Drive).
* **مقارنة النماذج:** اختبار خوارزميات (Naive Bayes, Logistic Regression, SVM) مع محولات نصية مختلفة.

## 📊 مقارنة أداء النماذج (Results)
بعد إجراء تجارب المقارنة (Benchmarking)، كانت النتائج كالتالي:

| المحول (Vectorizer) | النموذج (Model) | الدقة (Accuracy) | F1-Score |
| :--- | :--- | :--- | :--- |
| **CountVectorizer** | **Naive Bayes** | **87.50%** | **0.88** |
| TfidfVectorizer | Naive Bayes | 86.66% | 0.87 |
| CountVectorizer | Logistic Regression | 85.00% | 0.85 |
| TfidfVectorizer | SVM (Linear) | 83.88% | 0.84 |

> **النتيجة:** تم اختيار **Naive Bayes** مع **CountVectorizer** كأفضل نموذج للمشروع.

## 📂 هيكل المجلدات
* `notebooks/`: تحتوي على ملفات التجارب، التنظيف، والمقارنة.
* `data/`: (موجود على Google Drive) يحتوي على ملف `arabic_spam_data.csv`.
* `models/`: (موجود على Google Drive) يحتوي على النسخة النهائية من النموذج `best_spam_model.pkl`.

## 🛠️ التقنيات المستخدمة
* **Python 3.12**
* **Scikit-Learn:** لبناء النماذج والمحولات النصية.
* **Pandas:** لإدارة وهيكلة البيانات.
* **Pickle:** لحفظ وتصدير النماذج المدربة.

## 📝 كيفية التشغيل
1. قم بربط حساب Google Drive الخاص بك في Colab.
2. قم بتشغيل نوت بوك `02_Model_Benchmarking_and_Final_Selection.ipynb`.
3. استخدم الدالة `predict_email()` لاختبار أي نص عربي جديد.
