# 💡 ĐỀ ÁN DỰ ÁN: NỀN TẢNG HỌC TẬP GAME HÓA THÍCH ỨNG Y KHOA

> **Tên dự án (Dự kiến):** **MedVirtual** - *Adaptive Gamified Learning Management System (LMS) for Medical Education*
> **Định vị sản phẩm:** Hệ thống quản lý học tập game hóa thích ứng - giảng viên tạo môn học & up bài giảng thô (tùy chọn kiến trúc tòa nhà bộ môn), giao diện trang chủ là bản đồ RPG phi tuyến tính, sinh viên di chuyển vào khuôn viên bài học tương tác với NPC Giảng viên ảo (gửi email hỏi bài thật hoặc hỏi AI giải đáp) và vượt ải ca bệnh ảo Canvas 2D.
> **Trạng thái:** Phiên bản Ý tưởng Chi tiết & Kế hoạch MVP (Sẵn sàng phát triển)
> **Cập nhật cuối:** 2026-06-22

---

## 📑 Mục lục
1. [[#1. Định vị & Tầm nhìn sản phẩm (3 Lớp)]]
2. [[#2. Phạm vi MVP (Minimum Viable Product)]]
3. [[#3. Kiến trúc kỹ thuật hệ thống]]
4. [[#4. Trái tim hệ thống: Case Schema & Lesson Schema (Cấu trúc dữ liệu)]]
5. [[#5. Đặc tả chi tiết thiết kế Gameplay & Giao diện Canvas 2D]]
6. [[#6. Phương pháp cá nhân hóa thích ứng (Adaptive Personalization)]]
7. [[#7. Đánh giá rủi ro kỹ thuật & Chiến lược phòng vệ]]
8. [[#8. Lộ trình phát triển (Roadmap)]]

---

## 1. Định vị & Tầm nhìn sản phẩm (3 Lớp)

Không dừng lại ở "Một game y học" đơn lẻ hay một "LMS tĩnh" khô khan, **MedVirtual** tái định nghĩa trải nghiệm đào tạo y khoa thông qua kiến trúc 3 lớp thích ứng và game hóa thế giới ảo (RPG Campus Map):

```mermaid
graph TD
    classDef layerStyle fill:#f9f9f9,stroke:#333,stroke-width:2px;
    
    subgraph L3 ["Lớp 3: Thư viện & Cộng đồng học tập"]
        L3_Desc["Sinh viên & giảng viên đóng góp giáo án thô/ca lâm sàng ➔ AI chuẩn hóa ➔ Chia sẻ toàn hệ thống"]
    end
    
    subgraph L2 ["Lớp 2: Công cụ kiến tạo khóa học cho giảng viên - Authoring Tool"]
        L2_Desc["GV tạo môn học & chọn mẫu tòa nhà ➔ Up giáo án thô ➔ AI tự động trực quan hóa bài giảng và sinh ca bệnh"]
    end
    
    subgraph L1 ["Lớp 1: Bản đồ RPG phi tuyến tính & Lộ trình vượt ải"]
        L1_Desc["Di chuyển trên bản đồ RPG ➔ Vào tòa nhà bộ môn ➔ Học lý thuyết thích ứng ➔ Tương tác NPC Giảng viên ➔ Đấu Boss cuối màn"]
    end
    
    L3_Desc --> L2_Desc
    L2_Desc --> L1_Desc
    
    class L1,L2,L3 layerStyle;
```

### 🔴 Lớp 1: Bản đồ RPG phi tuyến tính & Lộ trình vượt ải (RPG Gamified Journey)
* **Bản đồ trường học phi tuyến tính (RPG Campus Map):** Sinh viên khám phá thế giới học tập như một game nhập vai 2D. Mỗi môn học là một ngôi nhà/tòa nhà có hình dáng đặc trưng của bộ môn đó. Đi vào ngôi nhà sẽ mở ra khuôn viên bên trong chứa các chặng học tập (stages).
* **Tương tác NPC Giảng viên ảo:** Cạnh mỗi chặng học sẽ có NPC đại diện cho giảng viên phụ trách bài học đó đứng cạnh. Sinh viên có thể trò chuyện với NPC để gửi email hỏi bài ngoài đời thật đến giảng viên hoặc hỏi AI giải đáp thắc mắc chuyên môn dựa trên nội dung bài học.
* **Cá nhân hóa nội dung lý thuyết (Adaptive Presentation):** Trực quan hóa giáo án theo sở thích sinh viên: hiển thị dạng sơ đồ/lưu đồ động (phong cách trực quan) hoặc tóm tắt mnemonics dễ nhớ (phong cách verbal).

### 🔴 Lớp 2: Công cụ kiến tạo khóa học cho Giảng viên (LMS Course Builder)
* **Quản trị lớp học & Lựa chọn Tòa nhà:** Giảng viên tạo môn học, thêm danh sách sinh viên, và được lựa chọn hình dáng/kiến trúc cho tòa nhà đại diện môn học của mình trên Bản đồ RPG (ví dụ: bệnh viện tim mạch, phòng cấp cứu hô hấp).
* **AI Soạn bài thông minh:** Giảng viên kéo thả tài liệu lý thuyết thô (.docx, .pdf). Agent AI tự động parse thành sơ đồ học tập thích ứng, dựng kịch bản NPC giảng viên ảo và sinh ca bệnh Boss thực hành cuối màn tương thích.
* **Giá trị cốt lõi:** Biến tài liệu tĩnh thành một thế giới game học tập 3D/2D sống động chỉ trong **10 phút**.

### 🔴 Lớp 3: Thư viện tri thức cộng đồng (Crowdsourced Knowledge Hub)
* **Vòng lặp đóng góp mở rộng:** Giảng viên và sinh viên giỏi trên toàn mạng lưới có thể đóng góp các bài giảng độc đáo hoặc ca lâm sàng hiếm gặp của mình.
* **AI Moderator:** Tự động ẩn danh hóa thông tin y tế nhạy cảm (De-identification), kiểm tra trùng lặp và định dạng y khoa chuẩn mực trước khi đưa vào thư viện chung để chia sẻ toàn trường.

---

## 2. Phạm vi MVP (Minimum Viable Product)

Để đảm bảo khả năng hoàn thiện xuất sắc trong thời gian thi ngắn, dự án áp dụng chiến lược **"Demo thực tế một lát cắt dọc cực chất + Trình bày tầm nhìn lớn rõ ràng"**.

| Tính năng | Trạng thái trong MVP | Phương án triển khai |
| :--- | :--- | :--- |
| **Chuyên khoa demo** | Tim mạch (Nội khoa) | Chuẩn bị sẵn 1 môn học gồm 3 bài học (chặng), tập trung vào các ca bệnh: Tăng huyết áp, Suy tim, Cơn đau thắt ngực. |
| **Luồng Giảng viên (LMS Builder)** | Làm thật (Interactive) | Tạo môn học ➔ Chọn template ngôi nhà ➔ Add sinh viên ➔ Up giáo án thô (.docx/.pdf) ➔ AI tự động chuyển đổi thành chặng học trực quan và sinh ca bệnh Boss tương ứng. |
| **Luồng Sinh viên - RPG Campus Map** | Làm thật (Interactive) | Bản đồ 2D Campus phi tuyến tính. Sinh viên điều khiển nhân vật di chuyển vào Tòa nhà Tim mạch để mở khuôn viên môn học. |
| **NPC Giảng viên ảo** | Làm thật (Interactive) | NPC đứng bên cạnh chặng bài học. Nhấp vào NPC hiển thị profile giảng viên thực, cho phép gửi mail hỏi bài trực tiếp hoặc chat với NPC (AI đóng vai giảng viên giải đáp dựa trên bài học). |
| **Học lý thuyết thích ứng (AI Visualizer)** | Làm thật (Interactive) | Sinh viên chọn phong cách hiển thị nội dung lý thuyết: "Sơ đồ trực quan" (vẽ flowchart/mindmap động bằng Mermaid.js) hoặc "Ngắn gọn dễ hiểu" (sử dụng mnemonics y học và ngôn từ đơn giản hóa). |
| **Game vận dụng cuối màn (Canvas 2D)** | Làm thật (Interactive) | Canvas 2D phòng cấp cứu tương tác (Point-and-click). Sinh hiệu suy yếu theo thời gian thực + Y lệnh sai kích hoạt bẫy biến chứng + Sàng lọc thông tin nhiễu để giải cứu bệnh nhân. |
| **Lớp An toàn Y tế & RAG** | Làm thật (Đơn giản) | Tích hợp RAG trên 5 - 10 phác đồ điều trị chuẩn của Bộ Y tế + Cổng duyệt thủ công của Giảng viên trước khi lưu kho bài học. |
| **Hồ sơ thích ứng & Multiplayer** | Giả lập / Roadmap | Trình bày giải thuật lý thuyết, lưu trữ vector năng lực và sở thích học tập của sinh viên để đề xuất nội dung. |

---

## 3. Kiến trúc kỹ thuật hệ thống

Hệ thống được chia làm 4 khối chức năng độc lập nhằm tối ưu hóa hiệu năng, độ trễ và khả năng xử lý học tập thích ứng trong không gian ảo game hóa:

```mermaid
graph LR
    subgraph A ["Khối A: Client (Web App Next.js)"]
        A1[Giao diện RPG Campus Map]
        A2[Giao diện thích ứng lý thuyết - Sơ đồ/Mnemonics]
        A3[Giao diện Giảng viên - LMS Builder]
        A4[Canvas 2D tương tác ER Room & AI Chat]
    end

    subgraph B ["Khối B: Backend (FastAPI + PostgreSQL)"]
        B1[API Gateway]
        B2[Case & Lesson DB - JSON Schemas]
        B3[User, Course & Enrollment DB]
        B4[Vitals State Machine & Lesson Engine]
        B5[Mail SMTP API Service]
    end

    subgraph C ["Khối C: Lớp AI (Multi-Agent Engine)"]
        C1[Agent Bệnh nhân - LLM Chat]
        C2[Agent Sinh ca & Lesson Generator]
        C3[Agent Chấm điểm & AI Mentor]
        C4[Agent Trực quan hóa lý thuyết - Document Visualizer]
        C5[Agent Giảng viên ảo - AI Lecturer NPC]
    end

    subgraph D ["Khối D: Lớp An toàn Y khoa"]
        D1[RAG Engine - ChromaDB/pgvector]
        D2[Kho Phác đồ Bộ Y tế / Guidelines]
        D3[Cổng phê duyệt của Giảng viên]
    end

    A1 & A2 & A3 & A4 <-->|API Requests| B1
    B1 <--> B2 & B3 & B4 & B5
    B1 <--> C1 & C2 & C3 & C4 & C5
    C1 & C2 & C4 & C5 --> D1
    D1 <--> D2
    C2 --> D3 --> B2
```

### Chi tiết các khối:
* **Khối A - Frontend:** Lựa chọn **Next.js (Web App)**. Tích hợp **RPG Map Engine** (sử dụng PhaserJS hoặc HTML5 Canvas) để dựng bản đồ trường học, xử lý di chuyển nhân vật học sinh và các va chạm tương tác với tòa nhà/NPC. Dùng Mermaid.js để hiển thị sơ đồ động thích ứng.
* **Khối B - Backend & DB:** **Python FastAPI** kết hợp **PostgreSQL**.
  * Bảng CSDL quản trị: `Courses` (môn học), `Enrollments` (danh sách lớp), `Lessons` (các chặng bài học), `Lecturer Profiles` (thông tin giảng viên thật).
  * Điều phối: **Vitals State Machine Engine** và **Lesson Engine** theo dõi tiến độ vượt ải.
  * Tích hợp **Mail SMTP API Service** để tiếp nhận yêu cầu gửi mail hỏi bài từ sinh viên và chuyển tiếp thành email thực tế đến hòm thư giảng viên ngoài đời.
* **Khối C - Lớp AI (Phần lõi):** Gồm 5 Agent chuyên biệt:
  1. *Agent Bệnh nhân:* Nhập vai bệnh nhân trong ca bệnh Boss cuối màn.
  2. *Agent Sinh ca & Lesson Generator:* Tự động dựng chặng học và ca bệnh tương ứng từ tài liệu giáo án thô.
  3. *Agent Chấm điểm & AI Mentor:* Hướng dẫn trong Learning Mode và chấm điểm Challenge Mode.
  4. *Agent Trực quan hóa lý thuyết (Document Visualizer):* Chuyển đổi bài giảng chữ thô thành sơ đồ Mermaid hoặc mnemonics.
  5. *Agent Giảng viên ảo (AI Lecturer NPC):* Nhập vai chính giảng viên phụ trách để chat trực tiếp, giải đáp các thắc mắc về bài học (sử dụng RAG trên tài liệu chặng học).
* **Khối D - Lớp An toàn Y khoa:** 
  * Cơ chế RAG đối chiếu chéo tài liệu học và ca bệnh do AI tạo ra với guidelines chuẩn của Bộ Y tế.
  * Cổng kiểm duyệt tối cao của giảng viên (Human-in-the-loop) để phê duyệt toàn bộ nội dung chặng học trước khi lưu kho.

## 4. Trái tim hệ thống: Case Schema & Lesson Schema (Cấu trúc dữ liệu)

Hệ thống sử dụng hai cấu trúc dữ liệu JSON cốt lõi để mô hình hóa bài học lý thuyết thích ứng và các ca bệnh thực hành giải đố cuối màn.

### 📄 4.1. Cấu trúc dữ liệu Chặng học tập (Lesson Schema)

Lesson Schema định nghĩa nội dung học lý thuyết của mỗi chặng, các định dạng trực quan hóa do AI tạo ra để thích ứng với phong cách của sinh viên, và liên kết thử thách Boss cuối màn.

```json
{
  "lesson_id": "LES-CARD-01",
  "course_id": "COURSE-TIM-MACH",
  "title": "Sinh lý bệnh học Cơn đau thắt ngực",
  "stage_number": 1,
  "raw_theory_summary": "Cơn đau thắt ngực xảy ra do sự mất cân bằng giữa cung cấp và nhu cầu oxy của cơ tim. Nguyên nhân chủ yếu do hẹp động mạch vành bởi mảng xơ vữa. Khi gắng sức, nhu cầu oxy tăng cao nhưng cung cấp không đủ dẫn đến thiếu máu cục bộ...",
  "adaptive_visualizations": {
    "visual_flowchart": {
      "style_name": "Sơ đồ dòng chảy (Flowchart)",
      "format": "mermaid",
      "content": "graph TD\n  A[Hẹp động mạch vành do xơ vữa] --> B[Hạn chế lưu lượng máu mạch vành]\n  B --> C[Mất cân bằng cung/cầu oxy cơ tim]\n  C -->|Khi gắng sức/xúc cảm| D[Thiếu máu cục bộ cơ tim]\n  D --> E[Chuyển hóa kị khí & Tích tụ Acid Lactic]\n  E --> F[Kích thích đầu mút sợi thần kinh cảm giác]\n  F --> G[Cơn đau thắt ngực ổn định]"
    },
    "simplified_mnemonics": {
      "style_name": "Mẹo ghi nhớ & Ngôn từ đơn giản",
      "format": "text",
      "content": "💡 Hãy nhớ quy tắc '3S' của Cơn đau thắt ngực ổn định:\n1. STRESS (Khởi phát do gắng sức cơ thể hoặc xúc động mạnh).\n2. SHORT (Cơn đau ngắn, thường kéo dài 2-5 phút, không quá 15 phút).\n3. STOP (Dừng lại nghỉ ngơi hoặc dùng Nitroglycerin xịt dưới lưỡi sẽ giảm đau hoàn toàn)."
    }
  },
  "stage_boss_challenge": {
    "challenge_type": "virtual_patient",
    "target_case_id": "CARD-001",
    "completion_criteria": {
      "minimum_score": 75,
      "required_must_do_actions": [
        "Chỉ định điện tâm đồ (ECG) tại giường",
        "Chẩn đoán chính xác Cơn đau thắt ngực ổn định"
      ]
    }
  }
}
```

### 📄 4.2. Cấu trúc dữ liệu Ca bệnh (Case Schema)

Case Schema định nghĩa cấu trúc bệnh nhân ảo đóng vai trò "Boss cuối màn" của mỗi chặng, điều khiển máy trạng thái sinh hiệu động và bẫy biến chứng.

```json
{
  "case_id": "CARD-001",
  "metadata": {
    "specialty": "Tim mạch",
    "target_level": "Y3",
    "difficulty_rating": 0.4
  },
  "patient_persona": {
    "name": "Nguyễn Văn A",
    "age": 58,
    "gender": "Nam",
    "personality": "Lo lắng, hay quên, chỉ khai tiền sử hút thuốc khi được hỏi kỹ về thói quen sinh hoạt",
    "speech_style": "Ngập ngừng, dùng từ ngữ dân dã (ví dụ: 'đau tức ngực như có đá đè' thay vì 'đau thắt ngực điển hình')"
  },
  "hidden_medical_truth": {
    "chief_complaint": "Đau ngực trái lan ra vai",
    "present_illness": "Đau xuất hiện khi gắng sức, kéo dài khoảng 5 phút, giảm khi nghỉ ngơi",
    "medical_history": "Tăng huyết áp 5 năm điều trị không liên tục, hút thuốc lá 20 bao.năm",
    "final_diagnosis": "Cơn đau thắt ngực ổn định / Tăng huyết áp độ II"
  },
  "clinical_investigations": {
    "ECG": {
      "trigger_command": "Đo điện tâm đồ tại giường",
      "result_text": "Nhịp xoang đều, tần số 80 l/p, có hình ảnh ST chênh xuống ở V5, V6",
      "image_url": "https://medvirtual.edu/assets/ecg_card001.png"
    },
    "troponin_t": {
      "trigger_command": "Xét nghiệm Troponin T",
      "result_text": "Troponin T: 0.01 ng/ml (Trong giới hạn bình thường)"
    }
  },
  "vitals_state_machine": {
    "initial_state": "stable",
    "states": {
      "stable": {
        "vitals": {
          "HR": 82,
          "BP": "140/90 mmHg",
          "RR": 18,
          "SpO2": 96,
          "Temp": 37.0
        },
        "decay_rules": {
          "trigger_after_seconds": 120,
          "next_state": "deteriorating_mild",
          "reason": "Thiếu ô-xy cơ tim kéo dài do không can thiệp kịp thời"
        }
      },
      "deteriorating_mild": {
        "vitals": {
          "HR": 105,
          "BP": "160/95 mmHg",
          "RR": 24,
          "SpO2": 92,
          "Temp": 37.0
        },
        "decay_rules": {
          "trigger_after_seconds": 60,
          "next_state": "critical",
          "reason": "Bệnh nhân bắt đầu rơi vào suy tim trái cấp mất bù"
        }
      },
      "critical": {
        "vitals": {
          "HR": 130,
          "BP": "80/50 mmHg",
          "RR": 32,
          "SpO2": 82,
          "Temp": 37.0
        },
        "decay_rules": {
          "trigger_after_seconds": 45,
          "next_state": "cardiac_arrest",
          "reason": "Rung thất / Ngừng tuần hoàn do thiếu oxy cơ tim nặng nề"
        }
      },
      "cardiac_arrest": {
        "vitals": {
          "HR": 0,
          "BP": "0/0 mmHg",
          "RR": 0,
          "SpO2": 0,
          "Temp": 37.0
        },
        "decay_rules": null
      }
    },
    "complication_traps": [
      {
        "trap_id": "TRAP-01",
        "name": "Truyền dịch quá tải thể tích",
        "trigger_actions": ["Chỉ định truyền dịch nhanh 500ml NaCl 0.9%"],
        "condition_state": "stable",
        "target_state": "critical",
        "complication_name": "Phù phổi cấp huyết động do quá tải tuần hoàn",
        "mentor_hint": "Bệnh nhân suy tim trái tiềm tàng mà em truyền dịch nhanh sẽ làm tăng gánh nặng tuần hoàn, đẩy bệnh nhân vào phù phổi cấp. Hãy nghe phổi bệnh nhân và dùng lợi tiểu quai (Furosemid) tiêm tĩnh mạch lập tức!"
      }
    ],
    "recovery_actions": [
      {
        "action_name": "Cho thở oxy qua mặt nạ 5 lít/phút",
        "current_state": "deteriorating_mild",
        "target_state": "stable",
        "effect_description": "Cải thiện SpO2 và giảm áp lực nhịp thở"
      },
      {
        "action_name": "Dùng Nitroglycerin xịt dưới lưỡi",
        "current_state": "stable",
        "target_state": "stable",
        "effect_description": "Giãn vành, giảm cơn đau thắt ngực tức thì"
      }
    ]
  },
  "diagnostic_distractors": [
    {
      "type": "medical_history",
      "detail": "Bệnh nhân phàn nàn đau mỏi cột sống thắt lưng mãn tính mỗi khi thay đổi thời tiết",
      "relevance": "Nhiễu hoàn toàn, không liên quan đến cơn đau thắt ngực cấp."
    },
    {
      "type": "clinical_sign",
      "detail": "Có tiếng thổi nhẹ ở khớp gối bên phải do thoái hóa cũ",
      "relevance": "Nhiễu lâm sàng."
    }
  ],
  "mentor_guidance": {
    "stuck_scenarios": [
      {
        "seconds_inactive": 45,
        "hint": "Bệnh nhân đang đau tức ngực lan ra vai trái. Em có nghĩ nên tiến hành đo ngay một điện tâm đồ (ECG) tại giường không?"
      }
    ]
  },
  "grading_rubric": {
    "must_do_actions": [
      {"action": "Hỏi về tiền sử tăng huyết áp của gia dịch hoặc bản thân", "points": 10},
      {"action": "Chỉ định điện tâm đồ (ECG) lúc nghỉ", "points": 15},
      {"action": "Chẩn đoán chính xác Cơn đau thắt ngực ổn định", "points": 30}
    ],
    "dangerous_actions": [
      {"action": "Chỉ định chụp mạch vành khi chưa đo ECG", "penalty_points": -20},
      {"action": "Cho ra viện ngay mà không tư vấn thay đổi lối sống", "penalty_points": -15}
    ]
  }
}
```

---

## 5. Đặc tả chi tiết thiết kế Gameplay & Giao diện Canvas 2D

MedVirtual tích hợp cơ chế quản lý học tập game hóa triệt để dưới dạng một game nhập vai (RPG) khám phá thế giới ảo kết hợp giải đố lâm sàng tương tác Canvas 2D.

### 🗺️ 5.1. Bản đồ trường học phi tuyến tính (RPG Campus Map)

Khi sinh viên đăng nhập vào hệ thống, thay vì nhìn thấy danh sách các khóa học dưới dạng văn bản tĩnh, họ sẽ được chào đón bởi một bản đồ 2D RPG tương tác (Point-and-click / WASD di chuyển nhân vật):

* **Ngôi nhà bộ môn (Course House Theme):**
  * Mỗi môn học mà sinh viên đăng ký học sẽ xuất hiện như một **ngôi nhà/tòa nhà riêng biệt** trên bản đồ.
  * Giảng viên được chọn mẫu kiến trúc ngôi nhà phù hợp lúc tạo môn (ví dụ: Tòa nhà bộ môn Tim mạch có biểu tượng Nhịp tim đập nhẹ; Bộ môn Hô hấp có kiến trúc hình Lá phổi xanh mát).
  * Việc trình bày phi tuyến tính cho phép sinh viên tự do di chuyển nhân vật đi dạo quanh Campus để khám phá các tòa nhà môn học khác nhau.
  * Nhấp đúp hoặc di chuyển nhân vật chạm vào cửa ngôi nhà bộ môn sẽ đưa sinh viên vào **Khuôn viên trong nhà (House Interior Map)**.
* **Thiết kế Bản đồ mở rộng (Scalable Grid Map Design):**
  * Bản đồ RPG được quy hoạch sẵn theo hệ thống ô lưới (Grid-based layout).
  * Bên cạnh các ngôi nhà hiện có, bản đồ chứa các **lô đất trống (Empty Land Plots)** và các **con đường đá kéo dài** dẫn tới các khu vực dự phòng.
  * Khi giảng viên tạo thêm môn học mới (ví dụ: Khoa Tiêu Hóa, Khoa Thần Kinh), hệ thống sẽ tự động sinh ngôi nhà môn học đó tại các lô đất trống đã quy hoạch sẵn mà không gây xáo trộn hay phá vỡ bố cục ban đầu của thế giới ảo.

```
+-------------------------------------------------------------------+
|  [ Bản đồ Trường học ảo - MedVirtual Campus ]                      |
|                                                                   |
|      ( HỌC VIÊN )                                                 |
|          o                                                        |
|         /|\  --[Di chuyển]-->>                                    |
|         / \                                                       |
|                                 +------------+     +------------+ |
|                                 | Nhà Tim    |     | Nhà Hô     | |
|                                 | Mạch [❤]   |     | Hấp [☁]    | |
|                                 +------------+     +------------+ |
|                                                                   |
+-------------------------------------------------------------------+
```

![Giao diện Bản đồ Campus RPG 2.5D Tiếng Việt & Quy hoạch mở rộng](file:///C:/Users/admin/.gemini/antigravity/brain/3295a3b9-db35-41a4-ab58-333e7ca57a64/medvirtual_rpg_campus_map_viet_new_1782067794874.png)

### 🏫 5.2. Khuôn viên trong nhà & Hệ thống NPC Giảng viên ảo

Sau khi vào bên trong tòa nhà bộ môn, bản đồ trong nhà sẽ hiển thị một lộ trình học tập gồm các phòng học/khu vực tương ứng với từng bài học (chặng).

```
+-------------------------------------------------------------------+
|  [ Khuôn viên trong nhà - Bộ môn Tim Mạch ]                        |
|                                                                   |
|  +--------------------+   +--------------------+   +------------+ |
|  | Phòng: Đau ngực    |   | Phòng: Suy tim     |   | Khóa học   | |
|  |                    |   |                    |   | Khác...    | |
|  | [NPC Giảng Viên A] |   | [NPC Giảng Viên B] |   |            | |
|  +--------------------+   +--------------------+   +------------+ |
|                                                                   |
+-------------------------------------------------------------------+
```

* **Vị trí NPC Giảng viên (Virtual Lecturer NPCs):** 
  * Cạnh mỗi bài học (chặng) sẽ có một nhân vật **NPC đại diện cho giảng viên** phụ trách đứng trực.
  * Sinh viên điều khiển nhân vật lại gần NPC để mở ra bảng tùy chọn tương tác:
    * **Profile & Gửi Email thật:** Hiển thị thông tin học hàm, học vị, lĩnh vực nghiên cứu của giảng viên thật. Sinh viên có thể viết câu hỏi trực tiếp vào form và hệ thống sẽ tự động kích hoạt **Mail SMTP service** gửi thư điện tử thật ngoài đời đến hòm thư của giảng viên để hỏi bài.
    * **Chế độ AI Lecturer Chat:** Học sinh chọn hỏi đáp nhanh tại chỗ. Một khung chat sẽ mở ra, **Agent Giảng viên ảo (AI Lecturer NPC)** sẽ nhập vai chính vị giảng viên đó (sử dụng RAG trên tài liệu bài học, kết hợp với văn phong lịch sự, hài hước hay nghiêm túc đặc trưng được thiết lập sẵn) để giải đáp mọi thắc mắc lý thuyết của sinh viên liên quan đến chặng học.

![Giao diện Khuôn viên trong nhà & NPC Giảng viên](file:///C:/Users/admin/.gemini/antigravity/brain/3295a3b9-db35-41a4-ab58-333e7ca57a64/medvirtual_house_interior_viet_new2_1782067809023.png)

### 🎮 5.3. Trải nghiệm Vượt ải Lý thuyết & Thực hành (Canvas 2D Boss)

Mỗi chặng học sẽ chia làm 2 giai đoạn hành động:
1. **Vượt ải Lý thuyết (Study Phase):** Tương tác với NPC Giảng viên để học giáo trình trực quan thích ứng (sơ đồ Mermaid hoặc Mnemonics).
2. **Đấu Boss Thực hành (Assessment Phase):** Sau khi học xong lý thuyết, sinh viên nhấp chọn thử thách Boss. Giao diện Canvas 2D phòng cấp cứu ảo trực quan xuất hiện:
   * **Canvas 2D tương tác (ER Room Layout):** Sinh viên nhấp trực tiếp vào giường bệnh nhân để chat hỏi bệnh lâm sàng; nhấp tủ thuốc để kê đơn; nhấp máy đo ECG để đo điện tim động.
   * **Hạ gục Boss:** Sinh viên phải ổn định sinh hiệu bệnh nhân thành công dưới áp lực đếm ngược thời gian thực, ra y lệnh đúng tránh các bẫy biến chứng, và nhập chẩn đoán xác định chính xác theo Rubric để giành chiến thắng chặng và mở khóa bài học tiếp theo trên bản đồ.

![Giao diện Game Cấp cứu ảo 2D](file:///C:/Users/admin/.gemini/antigravity/brain/3295a3b9-db35-41a4-ab58-333e7ca57a64/medvirtual_er_boss_game_viet_new_1782067625189.png)

### 🎁 5.4. Hệ thống MedCoins & Cửa hàng trang phục Avatar (MedShop)

Nhằm tối ưu hóa động lực học tập tự chủ của sinh viên, MedVirtual áp dụng mô hình kinh tế game hóa:

* **Tùy chọn nhân vật đại diện (Avatar):** Sinh viên khi bắt đầu có thể tự do lựa chọn một con thú nhân hóa (như mèo, gấu trúc, cáo, hoặc gấu Koala) làm đại diện cho mình trên bản đồ RPG. Trang phục mặc định ban đầu là một chiếc áo blouse trắng y khoa cơ bản.
* **Cơ chế thưởng tiền ảo (MedCoins):**
  * Hoàn thành học tập lý thuyết ở mỗi chặng ➔ Nhận ngay **10 MedCoins**.
  * Giải cứu thành công bệnh nhân ảo ở ải Boss cuối màn ➔ Nhận từ **50 đến 100 MedCoins** tùy thuộc vào điểm số đạt được trên Rubric chấm điểm.
* **Cửa hàng thời trang MedShop:** 
  * Cho phép sinh viên sử dụng MedCoins để mua sắm, thay đổi trang phục (như bộ đồ phẫu thuật màu xanh SCRUBS, kính y khoa, ống nghe mạ vàng, hoặc mũ bác sĩ đặc biệt).
  * Việc cá nhân hóa avatar tạo nên yếu tố thi đua trên bảng vàng thành tích (Leaderboard) của lớp học.

| Giao diện Cửa hàng Avatar (MedShop) | Chân dung nhân vật bác sĩ đại diện |
| :---: | :---: |
| ![Giao diện MedShop](file:///C:/Users/admin/.gemini/antigravity/brain/3295a3b9-db35-41a4-ab58-333e7ca57a64/medvirtual_avatar_shop_viet_new_1782067612626.png) | ![Chú mèo Blouse trắng](file:///C:/Users/admin/.gemini/antigravity/brain/3295a3b9-db35-41a4-ab58-333e7ca57a64/medvirtual_pixel_avatar_concept_1782067179801.png) |

---

### ⚙️ 5.5. Giao diện Thiết lập Phong cách Học & Chọn chế độ

Để tối ưu hóa trải nghiệm học tập thích ứng, hệ thống cung cấp một bảng pop-up tùy chỉnh trước mỗi chặng lý thuyết hoặc thực hành:
* **Chọn phong cách học lý thuyết:** Sinh viên có thể chủ động chuyển đổi giữa **"Sơ đồ trực quan"** (sử dụng Mermaid.js dựng lưu đồ) và **"Mẹo ghi nhớ (Mnemonics)"** (dựng các mẹo từ ngữ vần điệu).
* **Chọn chế độ thực hành:** 
  * **Chế độ Học tập (AI hỗ trợ):** Bật hướng dẫn từ **Agent AI Mentor** giúp gợi ý từng bước xử trí và giải thích cặn kẽ lý do lâm sàng khi sinh viên bị kẹt.
  * **Chế độ Thử thách (Tính giờ):** Tắt mọi gợi ý từ AI, sinh hiệu của bệnh nhân ảo sẽ suy giảm nhanh hơn 1.5 lần, tính thời gian thực và xếp hạng điểm số trên Leaderboard để thi đua.

![Giao diện Thiết lập Phong cách Học & Chế độ Chơi](file:///C:/Users/admin/.gemini/antigravity/brain/3295a3b9-db35-41a4-ab58-333e7ca57a64/medvirtual_mode_selection_viet_1782068140508.png)

### 🧩 5.6. Hệ thống Mini-games Học tập Y khoa Đa dạng

Ngoài ca bệnh Boss Cấp cứu Canvas 2D cuối màn, MedVirtual tích hợp các mini-game nhỏ lồng ghép trong suốt chặng học để giảm bớt sự khô khan của lý thuyết:

* **Mini-game Dược lý Nối thẻ (Pharmacology matching):** Sinh viên tiến hành kéo thả để nối các loại thuốc tim mạch (Amlodipin, Metoprolol, Nitroglycerin...) với đúng cơ chế sinh lý bệnh học tương ứng (Chẹn kênh Canxi, Chẹn Beta, Giãn mạch vành...). Game có tính điểm và thưởng MedCoins.
* **Mini-game Quiz Runner (Huyết quản vượt chướng ngại vật):** Game 2D màn hình ngang, sinh viên điều khiển Avatar mèo bác sĩ chạy trong một lòng mạch máu. Phía trước xuất hiện chướng ngại vật là các mảng xơ vữa động mạch hoặc cục máu đông. Để phá vỡ chướng ngại vật và tiếp tục chạy, sinh viên phải trả lời nhanh các câu hỏi trắc nghiệm kiến thức y khoa dạng lựa chọn A, B, C, D xuất hiện trên màn hình.

| Mini-game Dược lý Nối thẻ | Mini-game Quiz Runner vượt chướng ngại vật |
| :---: | :---: |
| ![Mini-game Dược lý](file:///C:/Users/admin/.gemini/antigravity/brain/3295a3b9-db35-41a4-ab58-333e7ca57a64/medvirtual_pharmacology_game_viet_1782068151860.png) | ![Mini-game Quiz Runner](file:///C:/Users/admin/.gemini/antigravity/brain/3295a3b9-db35-41a4-ab58-333e7ca57a64/medvirtual_quiz_runner_game_viet_1782068169068.png) |

---

## 6. Phương pháp cá nhân hóa thích ứng (Adaptive Personalization)

Hệ thống kết hợp cả việc cá nhân hóa độ khó lâm sàng và cá nhân hóa phong cách học lý thuyết dựa trên hai vector động được lưu trữ của sinh viên:

### 📊 6.1. Vector Năng lực Sinh viên (Student Competency Vector)
$$\vec{C} = [C_{\text{hoiben}}, C_{\text{y_lenh}}, C_{\text{chan_doan}}, C_{\text{xu_tri}}]$$
* **Cập nhật:** Cập nhật điểm số sau mỗi lần sinh viên thực hành ca bệnh "Boss chặng".
* **Ứng dụng:** Điều chỉnh độ phức tạp (chỉ số sinh hiệu ban đầu, độ trễ thời gian, số lượng thông tin nhiễu) của ca bệnh tiếp theo cho phù hợp trình độ sinh viên.

### 📊 6.2. Vector Sở thích Học tập (Student Learning Preference Vector)
$$\vec{P} = [P_{\text{visual}}, P_{\text{verbal}}]$$
* **Cơ chế:** Khi sinh viên liên tục chọn xem bài học lý thuyết dưới dạng "Sơ đồ trực quan", giá trị $P_{\text{visual}}$ tăng lên. Ngược lại, nếu chọn "Ngắn gọn dễ hiểu" bằng chữ và Mnemonics, $P_{\text{verbal}}$ sẽ tăng lên.
* **Ứng dụng:** Ở các chặng học tập tiếp theo, AI Document Visualizer sẽ tự động hiển thị định dạng bài học mặc định tương ứng với phong cách có điểm số cao nhất của sinh viên, giảm thiểu thao tác và tối ưu hóa khả năng hấp thụ kiến thức.

---

## 7. Đánh giá rủi ro kỹ thuật & Chiến lược phòng vệ

Khi tham gia cuộc thi, đây là những câu hỏi phản biện chắc chắn ban giám khảo (đặc biệt là các chuyên gia y tế và công nghệ) sẽ đặt ra:

### ⚠️ Rủi ro 1: AI "ảo tưởng" (bịa thông tin lâm sàng hoặc sơ đồ lý thuyết sai lệch)
* **Giải pháp:** 
  * Áp dụng RAG đối chiếu trực tiếp dữ liệu bệnh án và sơ đồ Mermaid do AI sinh ra với phác đồ chuẩn của Bộ Y tế.
  * Giảng viên bắt buộc phải duyệt thủ công (Human-in-the-loop) bài học và ca bệnh mẫu trên màn hình LMS Builder trước khi phát hành cho sinh viên học.

### ⚠️ Rủi ro 2: Độ trễ (Latency) của máy trạng thái sinh hiệu động khi gọi API LLM
* **Giải pháp:** Máy trạng thái sinh hiệu động (`vitals_state_machine`) hoạt động hoàn toàn bằng các hàm logic cứng (IF-THEN tĩnh) trên Backend FastAPI và Frontend Next.js mà không cần gọi API LLM cho mỗi chu kỳ đếm ngược. LLM chỉ được sử dụng cho hội thoại và chấm điểm cuối cùng, giúp giảm độ trễ xuống dưới 100ms cho việc cập nhật sinh hiệu.

### ⚠️ Rủi ro 3: AI xử lý và vẽ sơ đồ Mermaid.js bị lỗi cú pháp đồ họa
* **Giải pháp:** Sử dụng JSON Schema nghiêm ngặt ép buộc AI chỉ xuất định dạng Mermaid hợp lệ. Triển khai thư viện kiểm tra cú pháp Mermaid ở Backend; nếu phát hiện lỗi cú pháp, hệ thống tự động yêu cầu AI sinh lại (Auto-retry) trước khi hiển thị cho giảng viên và sinh viên.

### ⚠️ Rủi ro 4: Hiệu năng render Bản đồ RPG 2D (Campus Map) gây giật lag trên các thiết bị hoặc trình duyệt cấu hình yếu
* **Giải pháp:**
  * Sử dụng engine render 2D WebGL siêu nhẹ (ví dụ: PixiJS hoặc PhaserJS) thay vì dựng đồ họa 3D phức tạp.
  * Tối ưu hóa sprite sheets (tập hợp hình ảnh ngôi nhà, nhân vật) bằng định dạng WebP nén và áp dụng cơ chế Lazy Loading (chỉ tải tài nguyên của ngôi nhà môn học đó khi sinh viên tương tác đi vào).
  * Thiết kế chế độ "Rút gọn tĩnh" (Flat/Fallback Mode) để tự động chuyển sang giao diện danh sách phẳng thông thường nếu phát hiện thiết bị sinh viên bị sụt giảm FPS dưới mức tối thiểu.

---

## 8. Lộ trình phát triển (Roadmap)

```mermaid
gantt
    title Kế hoạch Triển khai Dự án MedVirtual
    dateFormat  YYYY-MM-DD
    section Giai đoạn Thi (MVP)
    Thiết kế CSDL LMS & Case/Lesson Schema :active, 2026-06-22, 3d
    Lập trình Backend FastAPI & Logic Sinh hiệu : 4d
    Lập trình AI Document Visualizer Agent : 3d
    Xây dựng Bản đồ chặng & Canvas 2D (Next.js) : 6d
    Tích hợp AI Mentor & Trải nghiệm LMS game : 4d
    Thử nghiệm, tinh chỉnh & Slide thuyết trình : 4d
    section Tương lai (Post-Contest)
    Tích hợp Hồ sơ thích ứng thích nghi động : 2026-07-20, 15d
    Xây dựng Cổng đóng góp cộng đồng (Lớp 3) : 2026-08-04, 20d
    Mô phỏng sinh lý học chuyên sâu (Digital Twin) : 30d
```

- **Roadmap mở rộng:**
  - **Multiplayer ER (Phòng cấp cứu nhiều người chơi):** Cho phép các nhóm sinh viên cùng tham gia hội chẩn một ca bệnh nặng thời gian thực bằng cách nhấp chung vào một Canvas phòng bệnh 2D.
  - **Physiological Simulation Engine:** Kết hợp các phương trình vi phân thường (ODE) để mô phỏng sự thay đổi sinh lý thực tế của cơ thể (như nhịp tim thay đổi tương quan với lượng dịch truyền) thay vì chỉ sử dụng luật tĩnh.

---
*Tài liệu này được biên soạn và tối ưu cấu trúc bởi trợ lý AI Antigravity.*
