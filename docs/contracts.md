# Contracts

شكل البيانات المتفق عليه بين أجزاء المشروع. كل واحد يشتغل بـ Mock على أساسه.

> **قاعدة:** أي تعديل على الملف ده يتبلغ للكل في الجروب قبل الدمج. ممنوع تغيير اسم حقل أو نوعه من غير اتفاق.

**Version:** 0.1

## قيم ثابتة (Enums)

**intent**
`exam_excuse` | `course_registration` | `grade_appeal` | `transcript_request` | `other`

**category** (للـ Knowledge Base)
`Academic Procedures` | `Exam Procedures` | `Student Services`

**verification_status**
`verified` | `partially_verified` | `unverified`

**response status**
`needs_info` (محتاج معلومة من الطالب) | `answer` (فيه خطة جاهزة)

**faculty:** `FCI` (كلية الحاسبات والمعلومات)

---

## Contract 1: Chat (Frontend ↔ Backend)

`POST /api/chat`

**Request**
```json
{
  "conversation_id": "demo_001",
  "message": "أنا في تالتة حاسبات وعايزة أعتذر عن امتحان",
  "student": {
    "student_id": "demo_student_1",
    "faculty": "FCI",
    "department": "CS",
    "academic_year": 3
  }
}
```

**Response (لو محتاج معلومات)**
```json
{
  "conversation_id": "demo_001",
  "status": "needs_info",
  "reply": "ممكن تقوليلي سبب الاعتذار وتاريخ الامتحان؟",
  "missing_info": ["excuse_reason", "exam_date"],
  "action_plan": null
}
```

**Response (لو الخطة جاهزة)**
```json
{
  "conversation_id": "demo_001",
  "status": "answer",
  "reply": "جهزتلك خطة الاعتذار عن الامتحان.",
  "missing_info": [],
  "action_plan": { "...": "شكل Contract 4" }
}
```

---

## Contract 2: Intent Output (Member 4 → Coordinator)

دالة: `analyze_intent(message, student, history) -> dict`

```json
{
  "intent": "exam_excuse",
  "confidence": 0.9,
  "student": {
    "faculty": "FCI",
    "department": null,
    "academic_year": 3
  },
  "entities": {
    "course_name": null,
    "exam_date": null,
    "reason": null
  },
  "missing_info": ["reason", "exam_date"],
  "needs_clarification": true,
  "clarifying_questions": [
    "ما سبب الاعتذار؟",
    "ما تاريخ الامتحان؟"
  ]
}
```

ملاحظات:
- `confidence` رقم من 0 إلى 1.
- أي قيمة مش معروفة تكون `null` (مش نص فاضي).
- لو `needs_clarification = true` الـ Coordinator يرجع `status: needs_info` للطالب.

---

## Contract 3: Retrieval Output (Member 3 → Member 5)

دالة: `retrieve(query, category=None, top_k=5) -> dict`

```json
{
  "query": "شروط الاعتذار عن امتحان",
  "chunks": [
    {
      "chunk_id": "regulations_p12_c3",
      "text": "النص الرسمي كما هو في اللائحة...",
      "document": "لائحة الكلية",
      "title": "الاعتذار عن الامتحان",
      "category": "Exam Procedures",
      "page": 12,
      "academic_years": [1, 2, 3, 4],
      "last_verified": "2026-12-01",
      "score": 0.82
    }
  ]
}
```

ملاحظات:
- لو مفيش نتائج مناسبة: `"chunks": []` (مش خطأ).
- `score` من 0 إلى 1، الأعلى أفضل.
- `text` هو النص الأصلي من غير تعديل.

---

## Contract 4: Action Plan (Member 5 → Backend → Frontend)

```json
{
  "plan_id": "plan_001",
  "title": "خطة الاعتذار عن امتحان",
  "intent": "exam_excuse",
  "verification_status": "verified",
  "summary": "ملخص قصير للحالة والإجراء المطلوب",
  "steps": [
    {
      "order": 1,
      "title": "تقديم طلب الاعتذار",
      "description": "تقدمي بطلب كتابي لشؤون الطلاب خلال المدة المحددة.",
      "responsible": "شؤون الطلاب",
      "done": false,
      "source_ids": ["regulations_p12_c3"]
    }
  ],
  "required_documents": [
    {
      "name": "مستند يثبت العذر",
      "source_ids": ["regulations_p12_c3"]
    }
  ],
  "sources": [
    {
      "source_id": "regulations_p12_c3",
      "document": "لائحة الكلية",
      "page": 12,
      "excerpt": "مقتطف قصير من النص الرسمي"
    }
  ],
  "warnings": [
    "المدة المحددة للتقديم مش مذكورة في المصادر، راجعي شؤون الطلاب."
  ]
}
```

ملاحظات:
- كل خطوة ومستند لازم يكون ليهم `source_ids` تشير لعنصر في `sources`.
- معلومة من غير مصدر تتحط في `warnings` وتخلي الحالة `partially_verified` أو `unverified`.
- `done` بتتغير من الـ Frontend/Backend لما الطالب يعلّم الخطوة.
- لو `verification_status = "unverified"` الـ Frontend يعرض تنبيه واضح للطالب.

---

## Change Log
| التاريخ | التعديل | بواسطة |
|---|---|---|
| (التاريخ) | النسخة الأولى 0.1 | (اسمك) |
