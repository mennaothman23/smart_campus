# Smart Campus 🎓

نظام ذكي (Multi-Agent + RAG) يفهم احتياج الطالب وحالته الأكاديمية، ويبحث في لوائح وإجراءات الجامعة، ثم يجهز له **Action Plan** موثق بالمصادر (خطوات + مستندات + الجهة المسؤولة) ويتابع تنفيذه.

> مشروع مادة الذكاء الاصطناعي، كلية الحاسبات والمعلومات، جامعة طنطا.

## المشكلة
- المعلومات متفرقة بين ملفات PDF وجروبات ومواقع وشؤون الطلاب.
- الطالب مش عارف الإجراء المناسب لحالته.
- نفس السؤال إجابته بتختلف حسب الفرقة والحالة الأكاديمية.

## النطاق (Scope)
- كلية الحاسبات والمعلومات، جامعة طنطا فقط.
- 3 مجالات: Academic Procedures، Exam Procedures، Student Services.
- 8–10 مواضيع موثقة، والتركيز على سيناريو أساسي: **الاعتذار عن امتحان**.
- بيانات الطلاب تجريبية (Demo) ومش مربوطة بنظام الجامعة.

## المعمارية
```
Student → Coordinator Agent
            ├── Intent & Profile Agent
            ├── Knowledge Agent (RAG)
            ├── Procedure Agent
            └── Verification Agent
        → Personalized Action Plan
```

## التقنيات
| الجزء | الأداة |
|---|---|
| Frontend | Flutter Web |
| Backend | Python + FastAPI |
| Agents | Python Functions (Workflow بسيط) |
| Vector DB | ChromaDB |
| Database | SQLite |
| LLM | (يتحدد بعد التجربة) |

## هيكل المشروع
```
smart-campus/
├── frontend/   # Flutter Web
├── backend/    # FastAPI
├── ai/         # agents + rag
├── data/       # النصوص المعالجة والـ JSON
├── docs/       # contracts.md, RULES.md
└── README.md
```

## الفريق
| العضو | الدور | الفولدر |
|---|---|---|
| (الاسم) | Team Leader + Frontend | `frontend/`, `docs/` |
| (الاسم) | Backend + Integration | `backend/` |
| (الاسم) | RAG Engineer | `ai/rag/` |
| (الاسم) | Intent & Profile Agent | `ai/agents/` |
| (الاسم) | Procedure & Verification Agents | `ai/agents/` |
| (الاسم) | Data, QA & Evaluation | `data/` |

## قبل ما تبدأ
- اقرأ [`docs/RULES.md`](docs/RULES.md) (قواعد الشغل على Git).
- اقرأ [`docs/contracts.md`](docs/contracts.md) (شكل البيانات بين الأجزاء).
- انسخ `.env.example` باسم `.env` وحط مفاتيحك. **ممنوع ترفع `.env`.**

## التشغيل
> هيتملى لما كل جزء يجهز.

- Backend: _TBD_
- Frontend: _TBD_
- بناء الـ Knowledge Base: _TBD_
