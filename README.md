<html lang="th">
<head>
  <meta charset="UTF-8" />
  <title>School Trip X-ray – สแกนความเสี่ยงก่อนออกทริป</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    :root {
      --bg-gradient: linear-gradient(135deg, #1a237e, #283593, #5c6bc0);
      --card-bg: rgba(255, 255, 255, 0.96);
      --accent: #3949ab;
      --accent-soft: rgba(57, 73, 171, 0.1);
      --accent-strong: #303f9f;
      --danger: #e53935;
      --warning: #fb8c00;
      --success: #43a047;
      --text-main: #1f2933;
      --text-muted: #6b7280;
      --border-soft: #e5e7eb;
      --shadow-soft: 0 18px 45px rgba(15, 23, 42, 0.35);
      --radius-lg: 20px;
      --radius-xl: 28px;
      --transition-fast: 0.2s ease;
    }

    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
        sans-serif;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: radial-gradient(circle at top, #9fa8da 0, transparent 55%),
        var(--bg-gradient);
      color: var(--text-main);
      display: flex;
      justify-content: center;
      align-items: flex-start;
      padding: 32px 16px 40px;
    }

    .app-shell {
      width: 100%;
      max-width: 1080px;
      background: linear-gradient(
        145deg,
        rgba(255, 255, 255, 0.98),
        rgba(249, 250, 251, 0.98)
      );
      border-radius: var(--radius-xl);
      box-shadow: var(--shadow-soft);
      padding: 20px 20px 28px;
      position: relative;
      overflow: hidden;
    }

    @media (min-width: 768px) {
      .app-shell {
        padding: 28px 32px 32px;
      }
    }

    /* Header */
    .app-header {
      display: flex;
      gap: 16px;
      align-items: center;
      margin-bottom: 18px;
    }

    .app-icon {
      width: 52px;
      height: 52px;
      border-radius: 18px;
      background: radial-gradient(circle at 20% 0%, #ffeb3b, #fbc02d);
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 10px 30px rgba(251, 192, 45, 0.5);
      flex-shrink: 0;
    }

    .app-icon span {
      font-size: 26px;
    }

    .app-title {
      font-size: 1.4rem;
      font-weight: 700;
      color: var(--accent-strong);
      letter-spacing: 0.03em;
    }

    .app-subtitle {
      font-size: 0.9rem;
      color: var(--text-muted);
      margin-top: 4px;
      line-height: 1.45;
    }

    /* Steps */
    .step-indicator {
      display: flex;
      gap: 8px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }

    .step-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      border: 1px solid transparent;
      background: rgba(148, 163, 184, 0.12);
      color: #4b5563;
      cursor: pointer;
      transition: var(--transition-fast);
    }

    .step-pill span {
      font-weight: 600;
      font-size: 0.72rem;
      opacity: 0.9;
    }

    .step-pill.active {
      background: var(--accent-soft);
      color: var(--accent-strong);
      border-color: rgba(57, 73, 171, 0.3);
      box-shadow: 0 0 0 1px rgba(57, 73, 171, 0.15);
    }

    .step-pill .badge {
      width: 18px;
      height: 18px;
      border-radius: 999px;
      background: white;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.68rem;
      border: 1px solid rgba(148, 163, 184, 0.6);
    }

    .step-pill.active .badge {
      background: var(--accent-strong);
      color: #e3f2fd;
      border-color: transparent;
    }

    /* Layout */
    .main-layout {
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    @media (min-width: 960px) {
      .main-layout {
        flex-direction: row;
        align-items: flex-start;
      }
    }

    .panel {
      background: var(--card-bg);
      border-radius: var(--radius-lg);
      border: 1px solid rgba(226, 232, 240, 0.9);
      padding: 16px 16px 18px;
      position: relative;
      overflow: hidden;
    }

    .panel::before {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(
        circle at top right,
        rgba(129, 140, 248, 0.16),
        transparent 55%
      );
      pointer-events: none;
    }

    .panel-left {
      flex: 1.1;
    }

    .panel-right {
      flex: 0.95;
      min-width: min(100%, 360px);
    }

    .panel-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 10px;
    }

    .panel-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--accent-strong);
    }

    .panel-caption {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .divider {
      height: 1px;
      background: linear-gradient(
        90deg,
        rgba(148, 163, 184, 0.1),
        rgba(148, 163, 184, 0.5),
        rgba(148, 163, 184, 0.1)
      );
      margin: 8px 0 10px;
    }

    /* Form elements */
    .form-grid {
      display: grid;
      gap: 12px;
    }

    @media (min-width: 640px) {
      .form-grid.two-cols {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
    }

    label {
      font-size: 0.78rem;
      font-weight: 600;
      color: #374151;
      display: block;
      margin-bottom: 4px;
    }

    .field {
      margin-bottom: 4px;
    }

    .hint {
      font-size: 0.7rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    input[type="text"],
    input[type="number"],
    input[type="date"],
    select,
    textarea {
      width: 100%;
      border-radius: 11px;
      border: 1px solid #d1d5db;
      padding: 8px 10px;
      font-size: 0.82rem;
      outline: none;
      background: #f9fafb;
      transition: var(--transition-fast);
    }

    textarea {
      resize: vertical;
      min-height: 76px;
    }

    input:focus,
    select:focus,
    textarea:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 1px rgba(57, 73, 171, 0.28);
      background: #ffffff;
    }

    .radio-group {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .chip {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 5px 9px;
      border-radius: 999px;
      border: 1px solid #d1d5db;
      background: #f9fafb;
      font-size: 0.76rem;
      cursor: pointer;
      transition: var(--transition-fast);
    }

    .chip input {
      margin: 0;
    }

    .chip:hover {
      border-color: var(--accent);
      background: #eef2ff;
    }

    .chip input:checked + span {
      font-weight: 600;
      color: var(--accent-strong);
    }

    /* Buttons */
    .button-row {
      display: flex;
      justify-content: flex-end;
      gap: 8px;
      margin-top: 10px;
    }

    .btn {
      border-radius: 999px;
      padding: 8px 14px;
      border: none;
      cursor: pointer;
      font-size: 0.82rem;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-weight: 600;
      transition: transform 0.1s ease, box-shadow 0.1s ease, background 0.2s;
    }

    .btn-primary {
      background: linear-gradient(135deg, #3949ab, #303f9f);
      color: white;
      box-shadow: 0 8px 18px rgba(57, 73, 171, 0.45);
    }

    .btn-primary:hover {
      transform: translateY(-1px);
      box-shadow: 0 10px 24px rgba(57, 73, 171, 0.55);
    }

    .btn-secondary {
      background: #e5e7eb;
      color: #374151;
    }

    .btn-secondary:hover {
      background: #d1d5db;
    }

    .btn span.icon {
      font-size: 1rem;
    }

    /* Result / Score panel */
    .summary-section {
      font-size: 0.82rem;
      position: relative;
      z-index: 1;
    }

    .badge-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 8px;
      border-radius: 999px;
      font-size: 0.7rem;
      font-weight: 600;
    }

    .badge-low {
      background: rgba(67, 160, 71, 0.12);
      color: var(--success);
    }

    .badge-medium {
      background: rgba(251, 140, 0, 0.12);
      color: var(--warning);
    }

    .badge-high {
      background: rgba(229, 57, 53, 0.12);
      color: var(--danger);
    }

    .summary-block {
      background: rgba(248, 250, 252, 0.9);
      border-radius: 14px;
      padding: 10px 10px 9px;
      border: 1px dashed rgba(148, 163, 184, 0.8);
      margin-top: 8px;
    }

    .summary-block h4 {
      margin: 0 0 6px;
      font-size: 0.86rem;
    }

    .summary-list {
      padding-left: 18px;
      margin: 0;
    }

    .summary-list li {
      margin-bottom: 3px;
    }

    .summary-textarea {
      margin-top: 10px;
    }

    .summary-textarea textarea {
      font-family: "Sarabun", system-ui, sans-serif;
      font-size: 0.78rem;
      background: #f9fafb;
    }

    .pill-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-top: 4px;
    }

    .pill {
      font-size: 0.68rem;
      padding: 4px 7px;
      border-radius: 999px;
      background: rgba(148, 163, 184, 0.12);
      color: #4b5563;
    }

    .pill.danger {
      background: rgba(229, 57, 53, 0.1);
      color: #b71c1c;
    }

    .pill.warning {
      background: rgba(251, 140, 0, 0.1);
      color: #e65100;
    }

    .pill.success {
      background: rgba(67, 160, 71, 0.1);
      color: #1b5e20;
    }

    .footer-note {
      margin-top: 10px;
      font-size: 0.7rem;
      color: var(--text-muted);
      display: flex;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .footer-note span {
      opacity: 0.9;
    }

    /* Score block */
    .score-block {
      background: linear-gradient(
        135deg,
        rgba(57, 73, 171, 0.08),
        rgba(129, 140, 248, 0.12)
      );
      border-style: solid;
    }

    .score-row {
      display: flex;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }

    .score-main {
      font-size: 1.8rem;
      font-weight: 800;
      color: var(--accent-strong);
      min-width: 80px;
    }

    .score-label {
      font-size: 0.8rem;
      color: var(--text-muted);
      max-width: 220px;
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <header class="app-header">
      <div class="app-icon">
        <span>🛡️</span>
      </div>
      <div>
        <div class="app-title">School Trip X-ray – สแกนความเสี่ยงก่อนออกทริป</div>
        <div class="app-subtitle">
          เครื่องมือช่วยประเมินความเสี่ยงและประเมินการปฏิบัติตามหลักเกณฑ์ของระเบียบกระทรวงศึกษาธิการว่าด้วยการพานักเรียน 
          และนักศึกษาไปนอกสถานศึกษา พ.ศ. 2562 และที่แก้ไขเพิ่มเติม (ฉบับที่ 2) พ.ศ. 2563
        </div>
      </div>
    </header>

    <div class="step-indicator">
      <button class="step-pill active" type="button" data-step="1">
        <div class="badge">1</div>
        <span>ข้อมูลกิจกรรม</span>
      </button>
      <button class="step-pill" type="button" data-step="2">
        <div class="badge">2</div>
        <span>ประเมินความเสี่ยง</span>
      </button>
      <button class="step-pill" type="button" data-step="3">
        <div class="badge">3</div>
        <span>เช็กตามระเบียบ</span>
      </button>
      <button class="step-pill" type="button" data-step="4">
        <div class="badge">4</div>
        <span>สรุปผล &amp; รายงาน</span>
      </button>
    </div>

    <div class="main-layout">
      <!-- LEFT PANEL: FORM -->
      <section class="panel panel-left">
        <div class="panel-header">
          <div class="panel-title">แบบฟอร์มประเมิน</div>
          <div class="panel-caption">
            กรอกข้อมูลทีละส่วน จากนั้นไปที่ขั้นตอนที่ 4 เพื่อกด “ประเมินผล”
          </div>
        </div>
        <div class="divider"></div>

        <form id="eventForm">
          <!-- STEP 1: Basic info -->
          <div class="step step-1">
            <div class="form-grid">
              <div class="field">
                <label>ประเภทสถานศึกษา</label>
                <div class="radio-group">
                  <label class="chip">
                    <input
                      type="radio"
                      name="schoolType"
                      value="public"
                      checked
                    />
                    <span>โรงเรียนของรัฐ</span>
                  </label>
                  <label class="chip">
                    <input type="radio" name="schoolType" value="private" />
                    <span>โรงเรียนเอกชน</span>
                  </label>
                </div>
                <p class="hint">
                  ใช้เพื่อปรับเกณฑ์การเช็กตามระเบียบ (โรงเรียนเอกชนจะมีเงื่อนไขรายงานต่อผู้อนุญาต)
                </p>
              </div>

              <div class="field">
                <label for="schoolName">ชื่อสถานศึกษา</label>
                <input
                  type="text"
                  id="schoolName"
                  name="schoolName"
                  placeholder="เช่น โรงเรียนตัวอย่างวิทยา"
                />
              </div>

              <div class="field">
                <label for="eventName">ชื่อกิจกรรม / โครงการ</label>
                <input
                  type="text"
                  id="eventName"
                  name="eventName"
                  placeholder="เช่น ทัศนศึกษาแหล่งเรียนรู้นอกสถานศึกษา"
                />
              </div>

              <div class="field">
                <label>ประเภทการเดินทาง</label>
                <div class="radio-group">
                  <label class="chip">
                    <input
                      type="radio"
                      name="tripType"
                      value="day"
                      checked
                    />
                    <span>ไปเช้า–เย็นกลับ</span>
                  </label>
                  <label class="chip">
                    <input type="radio" name="tripType" value="overnight" />
                    <span>พักแรม</span>
                  </label>
                  <label class="chip">
                    <input type="radio" name="tripType" value="abroad" />
                    <span>นอกราชอาณาจักร</span>
                  </label>
                </div>
              </div>

              <div class="form-grid two-cols">
                <div class="field">
                  <label for="dateFrom">วันที่ไป</label>
                  <input
                    type="date"
                    id="dateFrom"
                    name="dateFrom"
                  />
                </div>
                <div class="field">
                  <label for="dateTo">วันที่กลับ</label>
                  <input
                    type="date"
                    id="dateTo"
                    name="dateTo"
                  />
                </div>
              </div>

              <div class="form-grid two-cols">
                <div class="field">
                  <label for="studentsCount">จำนวนนักเรียน (คน)</label>
                  <input
                    type="number"
                    id="studentsCount"
                    name="studentsCount"
                    min="1"
                    placeholder="เช่น 80"
                  />
                </div>
                <div class="field">
                  <label for="staffCount">จำนวนครู/ผู้ควบคุม (คน)</label>
                  <input
                    type="number"
                    id="staffCount"
                    name="staffCount"
                    min="1"
                    placeholder="เช่น 6"
                  />
                  <p class="hint">ใช้ประเมินอัตราส่วนผู้ควบคุมต่อนักเรียน</p>
                </div>
              </div>

              <div class="field">
                <label for="vehicleType">พาหนะที่ใช้ในการเดินทาง</label>
                <select id="vehicleType" name="vehicleType">
                  <option value="">-- เลือกพาหนะ --</option>
                  <option value="รถบัส">รถบัส</option>
                  <option value="รถยนต์">รถยนต์</option>
                  <option value="รถตู้">รถตู้</option>
                  <option value="รถไฟ">รถไฟ</option>
                  <option value="เครื่องบิน">เครื่องบิน</option>
                </select>
                <p class="hint">
                  ใช้ประกอบการพิจารณาด้านความปลอดภัยและการจัดการเดินทาง
                </p>
              </div>

              <div class="field">
                <label for="location">สถานที่/จังหวัด</label>
                <input
                  type="text"
                  id="location"
                  name="location"
                  placeholder="เช่น จังหวัดเชียงใหม่ / พิพิธภัณฑ์วิทยาศาสตร์"
                />
              </div>
            </div>
          </div>

          <!-- STEP 2: Risk assessment -->
          <div class="step step-2" style="display: none;">
            <div class="form-grid">
              <div class="field">
                <label for="activityRisk">
                  ระดับความเสี่ยงโดยลักษณะกิจกรรม
                </label>
                <select id="activityRisk" name="activityRisk">
                  <option value="1">เสี่ยงต่ำ (เช่น เข้าร่วมอบรมในอาคาร)</option>
                  <option value="2">
                    เสี่ยงปานกลาง (เช่น เดินชมแหล่งเรียนรู้กลางแจ้งทั่วไป)
                  </option>
                  <option value="3">
                    เสี่ยงสูง (เช่น ปีนเขา เล่นน้ำ กิจกรรมผจญภัย)
                  </option>
                </select>
              </div>

              <div class="field">
                <label for="areaRisk">ลักษณะพื้นที่/เส้นทาง</label>
                <select id="areaRisk" name="areaRisk">
                  <option value="1">
                    ทั่วไป มีทางเข้า–ออกชัดเจน ใกล้สถานพยาบาล
                  </option>
                  <option value="2">
                    ต่างจังหวัด หรือพื้นที่ห่างไกลระดับปานกลาง
                  </option>
                  <option value="3">
                    พื้นที่เสี่ยง เช่น ทางคดเคี้ยว ภูเขา น้ำตก ไกลสถานพยาบาล
                  </option>
                </select>
              </div>

              <div class="field">
                <label for="medicalPrep">
                  การเตรียมด้านสาธารณสุข/ปฐมพยาบาล
                </label>
                <select id="medicalPrep" name="medicalPrep">
                  <option value="1">
                    เตรียมครบ (ชุดปฐมพยาบาล ผู้รับผิดชอบเฉพาะ เจรจาโรงพยาบาลไว้แล้ว)
                  </option>
                  <option value="2">
                    เตรียมบางส่วน (มีชุดปฐมพยาบาล แต่ยังไม่มีผู้รับผิดชอบชัดเจน)
                  </option>
                  <option value="3">
                    ยังไม่ได้เตรียมอย่างเป็นระบบ
                  </option>
                </select>
              </div>

              <div class="field">
                <label for="insurance">
                  การจัดทำประกันอุบัติเหตุ/ประกันการเดินทางสำหรับนักเรียน
                </label>
                <select id="insurance" name="insurance">
                  <option value="1">มีความคุ้มครองครบนักเรียนทุกคน</option>
                  <option value="2">มีเฉพาะบางส่วนหรือบางกลุ่ม</option>
                  <option value="3">ยังไม่มี</option>
                </select>
              </div>

              <div class="field">
                <label for="transportRisk">
                  การคัดเลือกยานพาหนะและผู้ขับขี่
                </label>
                <select id="transportRisk" name="transportRisk">
                  <option value="1">
                    ตรวจสอบใบอนุญาต/สภาพรถ และประวัติผู้ขับขี่เรียบร้อย
                  </option>
                  <option value="2">ตรวจสอบบางส่วน</option>
                  <option value="3">
                    ยังไม่มีการตรวจสอบอย่างเป็นทางการ
                  </option>
                </select>
              </div>

              <div class="field">
                <label for="extraRiskNote">
                  หมายเหตุเพิ่มเติมเกี่ยวกับความเสี่ยง (ถ้ามี)
                </label>
                <textarea
                  id="extraRiskNote"
                  name="extraRiskNote"
                  placeholder="เช่น มีนักเรียนโรคประจำตัว ต้องเฝ้าระวังเป็นพิเศษ"
                ></textarea>
              </div>
            </div>
          </div>

          <!-- STEP 3: Compliance checklist -->
          <div class="step step-3" style="display: none;">
            <div class="form-grid">
              <div class="field">
                <label
                  for="planDoc"
                  title="อ้างอิง ข้อ 9 วรรคสอง ระเบียบฯ พ.ศ. 2562: ต้องจัดทำโครงการแนบคำขออนุญาต โดยมีชื่อโครงการ วัตถุประสงค์ ขั้นตอนการดำเนินงาน รายชื่อผู้ควบคุม รายชื่อนักเรียน แผนที่เส้นทาง และแผนสำรองกรณีฉุกเฉิน"
                >
                  จัดทำโครงการ/แผนการพาไปนอกสถานศึกษาเป็นลายลักษณ์อักษร
                  (ข้อ 9)
                </label>
                <select id="planDoc" name="planDoc" class="compliance-field">
                  <option value="done">ดำเนินการแล้ว</option>
                  <option value="pending">อยู่ระหว่างดำเนินการ</option>
                  <option value="no">ยังไม่ได้ดำเนินการ</option>
                </select>
              </div>

              <div class="field">
                <label
                  for="parentConsent"
                  title="อ้างอิง ข้อ 6 ระเบียบฯ พ.ศ. 2562: การพานักเรียนไปนอกสถานศึกษาต้องเป็นไปตามความสมัครใจของนักเรียน โดยความยินยอมของผู้ปกครองตามแบบที่กำหนดท้ายระเบียบ"
                >
                  ได้รับหนังสือยินยอมจากผู้ปกครองของนักเรียนทุกคน
                  (ข้อ 6)
                </label>
                <select
                  id="parentConsent"
                  name="parentConsent"
                  class="compliance-field"
                >
                  <option value="done">ครบถ้วนแล้ว</option>
                  <option value="pending">
                    อยู่ระหว่างรวบรวม/ยังไม่ครบทุกคน
                  </option>
                  <option value="no">ยังไม่ได้ดำเนินการ</option>
                </select>
              </div>

              <div class="field">
                <label
                  for="approval"
                  title="อ้างอิง ข้อ 7 (2) และข้อ 8 ระเบียบฯ พ.ศ. 2562 และฉบับที่ 2 พ.ศ. 2563: ต้องได้รับอนุญาตจากผู้มีอำนาจก่อนออกเดินทาง ตามประเภทการเดินทาง"
                >
                  การขออนุญาตจากผู้มีอำนาจตามระเบียบ ศธ (ข้อ 7, 8)
                </label>
                <select id="approval" name="approval" class="compliance-field">
                  <option value="done">ได้รับอนุญาตแล้ว</option>
                  <option value="pending">
                    ส่งคำขอแล้ว อยู่ระหว่างรออนุมัติ
                  </option>
                  <option value="no">ยังไม่ได้ยื่นขออนุญาต</option>
                </select>
                <p class="hint">
                  โรงเรียนเอกชนกรณีพักแรม/นอกราชอาณาจักร ต้องให้ผู้รับใบอนุญาตเป็นผู้อนุมัติ
                </p>
              </div>

              <div class="field">
                <label
                  for="reportBefore"
                  title="อ้างอิง ข้อ 9 วรรคท้าย (ที่แก้ไขโดยฉบับที่ 2 พ.ศ. 2563): สถานศึกษาเอกชนประเภทโรงเรียนในระบบต้องรายงานการพิจารณาอนุญาตต่อผู้อนุญาต ไม่น้อยกว่า 3 วันทำการก่อนวันเดินทาง"
                >
                  (เฉพาะโรงเรียนเอกชน) รายงานการพิจารณาอนุญาตต่อผู้อนุญาต
                  ก่อนเดินทาง (ข้อ 9 ฉบับแก้ไข)
                </label>
                <select
                  id="reportBefore"
                  name="reportBefore"
                  class="compliance-field"
                >
                  <option value="na">ไม่เกี่ยวข้อง / ไม่ใช่โรงเรียนเอกชน</option>
                  <option value="done">ดำเนินการแล้วตามกำหนดเวลา</option>
                  <option value="pending">
                    อยู่ระหว่างดำเนินการ/ใกล้ครบกำหนด
                  </option>
                  <option value="no">ยังไม่ได้ดำเนินการ</option>
                </select>
              </div>

              <div class="field">
                <label
                  for="safetyMeasure"
                  title="อ้างอิง ข้อ 7 (1)(4)(6)(7), ข้อ 10, ข้อ 12 ระเบียบฯ พ.ศ. 2562: ต้องคำนึงถึงความปลอดภัยเป็นอันดับแรก มีมาตรการดูแล การปฐมพยาบาล ระบบสื่อสาร และการดูแลระหว่างพักแรม"
                >
                  มีมาตรการดูแลความปลอดภัยระหว่างเดินทางและระหว่างกิจกรรม
                  (ข้อ 7, 10, 12)
                </label>
                <select
                  id="safetyMeasure"
                  name="safetyMeasure"
                  class="compliance-field"
                >
                  <option value="done">
                    มีแนวปฏิบัติชัดเจน แจ้งครู/นักเรียนแล้ว
                  </option>
                  <option value="pending">
                    กำลังจัดทำ/ยังไม่ได้สื่อสารให้ครบ
                  </option>
                  <option value="no">ยังไม่มีมาตรการที่ชัดเจน</option>
                </select>
              </div>

              <div class="field">
                <label
                  for="reportAfter"
                  title="อ้างอิง ข้อ 13 ระเบียบฯ พ.ศ. 2562 และข้อ 5 ฉบับที่ 2 พ.ศ. 2563: เมื่อกลับจากการพาไปนอกสถานศึกษาต้องจัดทำรายงานผลต่อผู้อนุญาต และกรณีเป็นโรงเรียนเอกชน ต้องรายงานต่อผู้อนุญาตภายใน 15 วัน"
                >
                  การจัดทำรายงานผลหลังเสร็จสิ้นกิจกรรม (ข้อ 13 และฉบับที่ 2)
                </label>
                <select
                  id="reportAfter"
                  name="reportAfter"
                  class="compliance-field"
                >
                  <option value="done">จัดทำเรียบร้อย/อยู่ในขั้นสรุปรายงาน</option>
                  <option value="pending">
                    วางโครงไว้แล้ว ยังไม่แล้วเสร็จ
                  </option>
                  <option value="no">ยังไม่ได้จัดทำ</option>
                </select>
                <p class="hint">
                  โรงเรียนเอกชนต้องรายงานผลต่อผู้อนุญาตภายในกำหนดหลังจบกิจกรรม
                </p>
              </div>
            </div>
          </div>

          <!-- STEP 4: Final instructions -->
          <div class="step step-4" style="display: none;">
            <p style="font-size: 0.84rem; margin-top: 0;">
              ตรวจสอบว่ากรอกข้อมูลครบทุกขั้นตอนแล้ว จากนั้นกดปุ่ม
              <strong>“ประเมินผล”</strong>
              เพื่อให้ระบบคำนวณคะแนนภาพรวมจาก 100 คะแนน
              แสดงประเด็นที่ยังไม่ถูกต้องตามระเบียบ
              และข้อเสนอแนะจากการประเมินความเสี่ยงอย่างชัดเจน
            </p>
            <p class="hint">
              หมายเหตุ:
              ผลการประเมินนี้เป็นเพียงเครื่องมือช่วยเบื้องต้น
              ไม่แทนที่ดุลยพินิจทางวิชาชีพหรือข้อกฎหมายของหน่วยงานที่เกี่ยวข้อง
            </p>

            <div class="button-row">
              <button
                type="button"
                class="btn btn-primary"
                id="evaluateBtn"
              >
                <span class="icon">✨</span>
                <span>ประเมินผล</span>
              </button>
            </div>
          </div>

          <div class="button-row">
            <button
              type="button"
              class="btn btn-secondary"
              id="prevStep"
            >
              <span class="icon">←</span>
              <span>ย้อนกลับ</span>
            </button>
            <button
              type="button"
              class="btn btn-primary"
              id="nextStep"
            >
              <span>ถัดไป</span>
              <span class="icon">→</span>
            </button>
          </div>
        </form>
      </section>

      <!-- RIGHT PANEL: SUMMARY (แสดงเฉพาะตอน Step 4) -->
      <section class="panel panel-right" id="summaryPanel">
        <div class="panel-header">
          <div class="panel-title">สรุปผลการประเมิน</div>
          <div class="panel-caption">
            แสดงคะแนนรวม ภาพรวมความเสี่ยง และความสอดคล้องตามระเบียบ
          </div>
        </div>
        <div class="divider"></div>

        <div class="summary-section" id="summarySection">
          <div id="scoreSummary">
            <div class="summary-block score-block">
              <h4>คะแนนภาพรวมจากการประเมิน (เต็ม 100)</h4>
              <div class="score-row">
                <div class="score-main" id="overallScore">– –</div>
                <div class="score-label" id="scoreLabel">
                  กรอกข้อมูลทั้ง 3 ขั้นตอนให้ครบถ้วน แล้วกด “ประเมินผล” ที่ขั้นตอนที่ 4
                  เพื่อดูคะแนนภาพรวม
                </div>
              </div>
            </div>
          </div>

          <div id="riskSummary">
            <div class="badge-pill badge-low" id="riskBadge">
              ระดับความเสี่ยงรวม: ยังไม่ประเมิน
            </div>
            <div class="summary-block" style="margin-top: 8px;">
              <h4>ภาพรวมความเสี่ยง</h4>
              <p class="hint">
                ดัชนีความเสี่ยงมีช่วงประมาณ 5–17 คะแนน
                ยิ่งคะแนนดัชนีสูงแสดงว่าความเสี่ยงโดยรวมสูงขึ้น
                (ต่างจากคะแนนภาพรวมเต็ม 100 ด้านบนซึ่งยิ่งสูงยิ่งดี)
              </p>
              <ul class="summary-list" id="riskDetails">
                <li>กรุณากรอกข้อมูลในแบบฟอร์มด้านซ้าย และกด “ประเมินผล”</li>
              </ul>
              <h4 style="margin-top:8px;">ข้อเสนอแนะจากการประเมินความเสี่ยง</h4>
              <ul class="summary-list" id="riskAdvice">
                <li>
                  ระบบจะแสดงข้อเสนอแนะเฉพาะจุด เช่น การเพิ่มจำนวนผู้ควบคุม
                  การเตรียมชุดปฐมพยาบาล หรือการจัดทำประกันอุบัติเหตุให้ครบถ้วน
                </li>
              </ul>
            </div>
          </div>

          <div id="complianceSummary" style="margin-top: 10px;">
            <div class="pill-row" id="compliancePills">
              <span class="pill">
                สถานะการปฏิบัติตามระเบียบ:
                <strong>ยังไม่ประเมิน</strong>
              </span>
            </div>
            <div class="summary-block">
              <h4>ข้อเสนอแนะด้านความสอดคล้องตามระเบียบ</h4>
              <ul class="summary-list" id="complianceDetails">
                <li>
                  เมื่อกด “ประเมินผล”
                  ระบบจะแสดงรายการที่ยังไม่ถูกต้องตามระเบียบ
                  และข้อที่ควรเร่งดำเนินการให้ครบถ้วน
                </li>
              </ul>
            </div>
          </div>

          <div class="summary-textarea">
            <label for="reportText">
              ข้อความสรุปรายงาน (สามารถคัดลอกไปวางในเอกสารได้)
            </label>
            <textarea
              id="reportText"
              rows="7"
              readonly
              placeholder="ข้อความสรุปรายงานจะปรากฏที่นี่หลังจากกดปุ่ม 'ประเมินผล'"
            ></textarea>
          </div>

          <div class="footer-note">
            <span>
              ⚖️ เครื่องมือนี้ช่วยให้โรงเรียนทบทวนความพร้อมด้านความปลอดภัย
              และความสอดคล้องตามระเบียบ ศธ ว่าด้วยการพานักเรียนและนักศึกษาไปนอกสถานศึกษา
            </span>
            <span>เวอร์ชันต้นแบบสำหรับทดลองใช้ในสถานศึกษา</span>
          </div>
        </div>
      </section>
    </div>
  </div>

  <script>
    // Step navigation
    const steps = Array.from(document.querySelectorAll(".step"));
    const stepPills = Array.from(document.querySelectorAll(".step-pill"));
    const nextBtn = document.getElementById("nextStep");
    const prevBtn = document.getElementById("prevStep");
    const evaluateBtn = document.getElementById("evaluateBtn");
    const summaryPanel = document.getElementById("summaryPanel");
    let currentStep = 1;

    function updateStepView() {
      // แสดง/ซ่อนเนื้อหาแต่ละ Step
      steps.forEach((s, idx) => {
        s.style.display = idx + 1 === currentStep ? "block" : "none";
      });

      // ไฮไลต์เม็ด Step ด้านบน
      stepPills.forEach((pill) => {
        const stepNum = Number(pill.dataset.step);
        pill.classList.toggle("active", stepNum === currentStep);
      });

      // ปุ่มย้อนกลับ/ถัดไป
      prevBtn.style.display = currentStep === 1 ? "none" : "inline-flex";
      nextBtn.style.display = currentStep === steps.length ? "none" : "inline-flex";

      // ปุ่มประเมินผลให้เห็นเฉพาะในขั้นตอนที่ 4
      if (evaluateBtn) {
        evaluateBtn.style.display = currentStep === 4 ? "inline-flex" : "none";
      }

      // แสดงแผงสรุปผล (ด้านขวา) เฉพาะตอน Step 4 เท่านั้น
      if (summaryPanel) {
        summaryPanel.style.display = currentStep === 4 ? "block" : "none";
      }
    }

    stepPills.forEach((pill) => {
      pill.addEventListener("click", () => {
        currentStep = Number(pill.dataset.step);
        updateStepView();
      });
    });

    nextBtn.addEventListener("click", () => {
      if (currentStep < steps.length) {
        currentStep += 1;
        updateStepView();
      }
    });

    prevBtn.addEventListener("click", () => {
      if (currentStep > 1) {
        currentStep -= 1;
        updateStepView();
      }
    });

    // เริ่มต้นให้เห็นเฉพาะ Step 1 และซ่อน Summary Panel
    updateStepView();

    // Validation before evaluation
    function validateForm() {
      const errors = [];

      const requiredTextIds = [
        "schoolName",
        "eventName",
        "dateFrom",
        "dateTo",
        "location",
      ];
      requiredTextIds.forEach((id) => {
        const el = document.getElementById(id);
        if (!el || !el.value.trim()) {
          errors.push(`กรุณากรอกข้อมูลในช่อง "${el.previousElementSibling ? el.previousElementSibling.innerText : id}" ให้ครบถ้วน`);
        }
      });

      const students = Number(
        document.getElementById("studentsCount").value || 0
      );
      const staff = Number(
        document.getElementById("staffCount").value || 0
      );
      if (!students || students <= 0) {
        errors.push("กรุณาระบุจำนวนนักเรียนให้ถูกต้อง");
      }
      if (!staff || staff <= 0) {
        errors.push("กรุณาระบุจำนวนครู/ผู้ควบคุมให้ถูกต้อง");
      }

      const vehicle = document.getElementById("vehicleType").value;
      if (!vehicle) {
        errors.push("กรุณาเลือกพาหนะที่ใช้ในการเดินทาง");
      }

      // ตรวจรายการเช็กตามระเบียบหลัก ๆ
      const complianceIds = [
        "planDoc",
        "parentConsent",
        "approval",
        "safetyMeasure",
        "reportAfter",
      ];
      complianceIds.forEach((id) => {
        const el = document.getElementById(id);
        if (!el || !el.value) {
          errors.push("กรุณาตรวจสอบส่วนเช็กตามระเบียบให้ครบถ้วน");
        }
      });

      // กรณีโรงเรียนเอกชนให้ใส่ reportBefore ด้วย
      const schoolType = document.querySelector(
        'input[name="schoolType"]:checked'
      )?.value;
      if (schoolType === "private") {
        const reportBefore = document.getElementById("reportBefore").value;
        if (!reportBefore || reportBefore === "na") {
          errors.push(
            "กรุณาเลือกสถานะการรายงานต่อผู้อนุญาตก่อนเดินทาง (เฉพาะโรงเรียนเอกชน)"
          );
        }
      }

      if (errors.length > 0) {
        alert(errors.join("\n"));
        return false;
      }
      return true;
    }

    // Evaluation logic
    function evaluateRisk() {
      const activityRisk = Number(
        document.getElementById("activityRisk").value || 1
      );
      const areaRisk = Number(document.getElementById("areaRisk").value || 1);
      const medicalPrep = Number(
        document.getElementById("medicalPrep").value || 1
      );
      const insurance = Number(document.getElementById("insurance").value || 1);
      const transportRisk = Number(
        document.getElementById("transportRisk").value || 1
      );

      const students = Number(
        document.getElementById("studentsCount").value || 0
      );
      const staff = Number(document.getElementById("staffCount").value || 0);

      let ratioScore = 0;
      let ratioText = "ไม่ได้ระบุจำนวนครูและนักเรียนครบถ้วน";
      const riskAdvice = [];

      if (students > 0 && staff > 0) {
        const ratio = students / staff; // นักเรียนต่อ 1 ครู
        if (ratio <= 15) {
          ratioScore = 0;
          ratioText =
            "อัตราครูต่อจำนวนนักเรียนอยู่ในระดับที่ดี (≤ 1:15)";
        } else if (ratio <= 20) {
          ratioScore = 1;
          ratioText =
            "อัตราครูต่อจำนวนนักเรียนอยู่ในระดับพอใช้ (ประมาณ 1:16–1:20)";
          riskAdvice.push(
            "หากเป็นไปได้ ควรเพิ่มจำนวนครู/ผู้ควบคุมเพื่อให้ดูแลนักเรียนได้ทั่วถึงยิ่งขึ้น"
          );
        } else {
          ratioScore = 2;
          ratioText =
            "อัตราครูต่อจำนวนนักเรียนค่อนข้างสูง ควรเพิ่มจำนวนผู้ควบคุม";
          riskAdvice.push(
            "ควรจัดครูหรือผู้ช่วยผู้ควบคุมเพิ่ม เพื่อให้เป็นไปตามหลักความปลอดภัยและลดภาระต่อผู้ควบคุมแต่ละคน"
          );
        }
      }

      const totalScore =
        activityRisk +
        areaRisk +
        medicalPrep +
        insurance +
        transportRisk +
        ratioScore;

      let level = "ยังไม่ประเมิน";
      let badgeClass = "badge-low";
      const riskDetails = [];

      if (totalScore <= 7) {
        level = "เสี่ยงต่ำ";
        badgeClass = "badge-low";
      } else if (totalScore <= 11) {
        level = "เสี่ยงปานกลาง";
        badgeClass = "badge-medium";
      } else {
        level = "เสี่ยงสูง";
        badgeClass = "badge-high";
      }

      riskDetails.push(
        `คะแนนดัชนีความเสี่ยงโดยประมาณ: ${totalScore} จากช่วงประมาณ 5–17 คะแนน (ยิ่งคะแนนสูงยิ่งเสี่ยง) จัดอยู่ในกลุ่ม <strong>${level}</strong>`
      );
      riskDetails.push(
        `ลักษณะกิจกรรม: เลือกระดับความเสี่ยง = ${activityRisk} คะแนน`
      );
      riskDetails.push(
        `ลักษณะพื้นที่/เส้นทาง: ${areaRisk} คะแนน / สภาพพื้นที่และระยะทางมีผลต่อการตอบสนองเมื่อเกิดเหตุฉุกเฉิน`
      );
      riskDetails.push(
        `การเตรียมด้านสาธารณสุข/ปฐมพยาบาล: ${medicalPrep} คะแนน (หากยังไม่มีผู้รับผิดชอบชัดเจน ควรพิจารณาแต่งตั้งและเตรียมอุปกรณ์เพิ่มเติม)`
      );
      riskDetails.push(
        `การจัดทำประกันอุบัติเหตุ/การเดินทาง: ${insurance} คะแนน (ควรให้ความคุ้มครองนักเรียนครบทุกคน)`
      );
      riskDetails.push(
        `การคัดเลือกยานพาหนะและผู้ขับขี่: ${transportRisk} คะแนน (การตรวจสอบใบอนุญาตและสภาพรถช่วยลดความเสี่ยงด้านอุบัติเหตุได้อย่างมาก)`
      );
      riskDetails.push(ratioText);

      // ข้อเสนอแนะจากค่าที่เลือก
      if (activityRisk === 3) {
        riskAdvice.push(
          "ควรกำหนดกติกาความปลอดภัยของกิจกรรมที่ชัดเจน เช่น การใช้หมวกนิรภัย เสื้อชูชีพ หรือการซ้อมแผนก่อนลงมือจริง"
        );
      }
      if (areaRisk === 3) {
        riskAdvice.push(
          "พื้นที่มีความเสี่ยงค่อนข้างสูง ควรกำหนดจุดเช็กชื่อและจุดพักหลักให้ชัดเจน พร้อมประสานหน่วยงานในพื้นที่ล่วงหน้า"
        );
      }
      if (medicalPrep >= 2) {
        riskAdvice.push(
          "ควรจัดให้มีผู้รับผิดชอบด้านปฐมพยาบาลโดยเฉพาะ พร้อมเบอร์ติดต่อโรงพยาบาล/หน่วยแพทย์ฉุกเฉินใกล้เคียง"
        );
      }
      if (insurance >= 2) {
        riskAdvice.push(
          "ควรตรวจสอบและจัดให้มีประกันอุบัติเหตุ/ประกันการเดินทางสำหรับนักเรียนทุกคนก่อนออกเดินทาง"
        );
      }
      if (transportRisk >= 2) {
        riskAdvice.push(
          "ควรเพิ่มขั้นตอนตรวจสอบสภาพรถ/ใบอนุญาตและประวัติผู้ขับขี่ให้รัดกุมก่อนเดินทาง"
        );
      }

      const extraNote = document.getElementById("extraRiskNote").value.trim();
      if (extraNote) {
        riskAdvice.push(
          `ประเด็นต้องเฝ้าระวังเพิ่มเติมจากผู้ประเมิน: ${extraNote}`
        );
      }

      const riskBadge = document.getElementById("riskBadge");
      riskBadge.className = `badge-pill ${badgeClass}`;
      riskBadge.innerHTML = `ระดับความเสี่ยงรวม: <strong>${level}</strong>`;

      const riskDetailsEl = document.getElementById("riskDetails");
      riskDetailsEl.innerHTML = riskDetails
        .map((t) => `<li>${t}</li>`)
        .join("");

      const riskAdviceEl = document.getElementById("riskAdvice");
      if (riskAdvice.length) {
        riskAdviceEl.innerHTML = riskAdvice
          .map((t) => `<li>${t}</li>`)
          .join("");
      } else {
        riskAdviceEl.innerHTML =
          "<li>จากข้อมูลที่ระบุ ระบบไม่พบข้อเสนอแนะด้านความเสี่ยงเพิ่มเติมเป็นพิเศษ</li>";
      }

      return { level, totalScore, riskAdvice };
    }

    function evaluateCompliance() {
      const fields = Array.from(
        document.querySelectorAll(".compliance-field")
      );
      const schoolType = document.querySelector(
        'input[name="schoolType"]:checked'
      )?.value;

      let done = 0;
      let pending = 0;
      let no = 0;
      const criticalIssues = [];
      const warnings = [];

      fields.forEach((field) => {
        const val = field.value;
        const labelText = field
          .closest(".field")
          .querySelector("label").innerText.trim();

        if (val === "done") {
          done++;
        } else if (val === "pending") {
          pending++;
          warnings.push(`ควรเร่งให้แล้วเสร็จก่อนเดินทาง: ${labelText}`);
        } else if (val === "no") {
          no++;
          criticalIssues.push(`ยังไม่ได้ดำเนินการ: ${labelText}`);
        } else if (val === "na") {
          // ข้าม
        }
      });

      if (schoolType === "private") {
        const reportBefore = document.getElementById("reportBefore").value;
        const reportAfter = document.getElementById("reportAfter").value;
        if (reportBefore === "pending" || reportBefore === "no") {
          criticalIssues.push(
            "โรงเรียนเอกชนควรดำเนินการรายงานต่อผู้อนุญาตก่อนเดินทางให้ครบถ้วนตามข้อ 9 (ฉบับที่ 2 พ.ศ. 2563)"
          );
        }
        if (reportAfter === "pending" || reportAfter === "no") {
          warnings.push(
            "ควรวางแผนจัดทำรายงานผลหลังเสร็จกิจกรรมและส่งต่อผู้อนุญาตภายใน 15 วัน ตามข้อ 13 และฉบับที่ 2 พ.ศ. 2563"
          );
        }
      }

      const pillsContainer = document.getElementById("compliancePills");
      pillsContainer.innerHTML = "";

      const totalRelevant = fields.filter((f) => f.value !== "na").length;
      const baseText = `ดำเนินการแล้ว ${done}/${totalRelevant} รายการ`;
      let statusText = "อยู่ระหว่างดำเนินการ";
      let statusClass = "warning";

      if (no === 0 && pending === 0) {
        statusText = "สอดคล้องตามระเบียบโดยภาพรวม";
        statusClass = "success";
      } else if (no > 0) {
        statusText = "ยังมีประเด็นสำคัญที่ต้องดำเนินการ";
        statusClass = "danger";
      }

      const mainPill = document.createElement("span");
      mainPill.className = `pill ${statusClass}`;
      mainPill.innerHTML = `สถานะการปฏิบัติตามระเบียบ: <strong>${statusText}</strong> (${baseText})`;
      pillsContainer.appendChild(mainPill);

      if (no > 0) {
        const pillCritical = document.createElement("span");
        pillCritical.className = "pill danger";
        pillCritical.textContent = `รายการสำคัญที่ยังไม่ดำเนินการ: ${no} รายการ`;
        pillsContainer.appendChild(pillCritical);
      }
      if (pending > 0) {
        const pillPending = document.createElement("span");
        pillPending.className = "pill warning";
        pillPending.textContent = `รายการที่อยู่ระหว่างดำเนินการ: ${pending} รายการ`;
        pillsContainer.appendChild(pillPending);
      }

      const detailsEl = document.getElementById("complianceDetails");
      const items = [];
      if (criticalIssues.length) {
        items.push(
          "<strong>ประเด็นสำคัญที่ควรเร่งดำเนินการ:</strong>",
          ...criticalIssues
        );
      }
      if (warnings.length) {
        items.push(
          "<strong>ข้อเสนอแนะเพื่อให้ครบถ้วน:</strong>",
          ...warnings
        );
      }
      if (!items.length) {
        items.push(
          "จากข้อมูลที่ระบุ ระบบไม่พบประเด็นที่ยังไม่ได้ดำเนินการ สามารถใช้ผลการประเมินนี้ประกอบการอนุมัติกิจกรรมได้"
        );
      }

      detailsEl.innerHTML = items.map((t) => `<li>${t}</li>`).join("");
      return {
        done,
        pending,
        no,
        totalRelevant,
        statusText,
        statusClass,
        criticalIssues,
        warnings,
      };
    }

    function buildReportText(riskResult, complianceResult, finalScore) {
      const schoolName =
        document.getElementById("schoolName").value || "....................";
      const eventName =
        document.getElementById("eventName").value || "กิจกรรมนอกสถานศึกษา";
      const dateFrom =
        document.getElementById("dateFrom").value || "..........";
      const dateTo = document.getElementById("dateTo").value || "..........";
      const location =
        document.getElementById("location").value || "....................";
      const students = document.getElementById("studentsCount").value || "-";
      const staff = document.getElementById("staffCount").value || "-";
      const vehicle =
        document.getElementById("vehicleType").value || "....................";
      const schoolType = document.querySelector(
        'input[name="schoolType"]:checked'
      )?.value;

      const typeText =
        schoolType === "private"
          ? "โรงเรียนเอกชน"
          : "สถานศึกษาของรัฐหรือหน่วยงานในสังกัด";

      const lines = [];

      lines.push(
        `รายงานสรุปการประเมินความเสี่ยงและความสอดคล้องตามระเบียบกระทรวงศึกษาธิการ ว่าด้วยการพานักเรียน และนักศึกษาไปนอกสถานศึกษา พ.ศ. 2562 และที่แก้ไขเพิ่มเติม (ฉบับที่ 2) พ.ศ. 2563`
      );
      lines.push(
        `กิจกรรม: ${eventName}  สถานศึกษา: ${schoolName} (${typeText})`
      );
      lines.push(
        `วันจัดกิจกรรม: ${dateFrom} ถึง ${dateTo}  สถานที่/จังหวัด: ${location}`
      );
      lines.push(
        `จำนวนนักเรียนเข้าร่วม: ${students} คน  ครู/ผู้ควบคุม: ${staff} คน  พาหนะที่ใช้ในการเดินทาง: ${vehicle}`
      );
      lines.push("");
      lines.push(
        `คะแนนภาพรวมจากการประเมิน: ${finalScore} คะแนน (เต็ม 100 คะแนน)`
      );
      lines.push(
        `1. ผลการประเมินความเสี่ยง: โดยภาพรวมจัดอยู่ในระดับ "${riskResult.level}" (คะแนนดัชนีความเสี่ยงรวมประมาณ ${riskResult.totalScore} คะแนน จากช่วงประมาณ 5–17 คะแนน ซึ่งยิ่งคะแนนสูงยิ่งสะท้อนระดับความเสี่ยงที่สูงขึ้น) จากการพิจารณาลักษณะกิจกรรม ลักษณะพื้นที่ การเตรียมด้านสาธารณสุข ประกันอุบัติเหตุ และการคัดเลือกยานพาหนะ/ผู้ขับขี่`
      );
      lines.push(
        `2. ผลการตรวจสอบความสอดคล้องตามระเบียบ: จากจำนวนรายการที่เกี่ยวข้องทั้งหมด ${complianceResult.totalRelevant} รายการ พบว่าดำเนินการแล้ว ${complianceResult.done} รายการ อยู่ระหว่างดำเนินการ ${complianceResult.pending} รายการ และยังไม่ได้ดำเนินการ ${complianceResult.no} รายการ โดยภาพรวมถือว่า "${complianceResult.statusText}"`
      );

      if (
        complianceResult.criticalIssues &&
        complianceResult.criticalIssues.length
      ) {
        lines.push(
          `3. ประเด็นสำคัญที่ยังไม่ถูกต้องตามระเบียบหรือยังไม่ได้ดำเนินการ (ควรเร่งดำเนินการก่อนการเดินทางจริง):`
        );
        complianceResult.criticalIssues.forEach((issue) => {
          lines.push(`   - ${issue}`);
        });
      } else {
        lines.push(
          `3. จากผลการประเมินครั้งนี้ ไม่พบประเด็นสำคัญที่ยังไม่ถูกต้องตามระเบียบในรายการที่ตรวจสอบ`
        );
      }

      if (riskResult.riskAdvice && riskResult.riskAdvice.length) {
        lines.push(
          `4. ข้อเสนอแนะจากการประเมินความเสี่ยง (เพื่อเพิ่มความปลอดภัยและลดโอกาสการเกิดเหตุไม่พึงประสงค์):`
        );
        riskResult.riskAdvice.forEach((advice) => {
          lines.push(`   - ${advice}`);
        });
      }

      if (
        complianceResult.warnings &&
        complianceResult.warnings.length
      ) {
        lines.push(
          `5. ข้อเสนอแนะอื่น ๆ เพื่อให้การปฏิบัติตามระเบียบครบถ้วนและเป็นระบบยิ่งขึ้น:`
        );
        complianceResult.warnings.forEach((w) => {
          lines.push(`   - ${w}`);
        });
      }

      lines.push(
        `ทั้งนี้ ผลการประเมินฉบับนี้เป็นเพียงเครื่องมือช่วยในการทบทวนความพร้อมด้านความปลอดภัยและการปฏิบัติตามระเบียบ ไม่อาจใช้แทนการพิจารณาตามดุลยพินิจของผู้บริหารสถานศึกษาและหน่วยงานที่มีอำนาจอนุมัติได้โดยสมบูรณ์`
      );

      return lines.join("\n");
    }

    function updateScoreDisplay(finalScore) {
      const scoreEl = document.getElementById("overallScore");
      const labelEl = document.getElementById("scoreLabel");

      scoreEl.textContent = `${finalScore}`;
      let label = "";
      if (finalScore >= 85) {
        label =
          "คะแนนอยู่ในระดับดีมาก สะท้อนว่าการเตรียมความพร้อมและการปฏิบัติตามระเบียบอยู่ในระดับที่น่าเชื่อถือ สามารถใช้ผลประเมินประกอบการอนุมัติได้";
      } else if (finalScore >= 70) {
        label =
          "คะแนนอยู่ในระดับดี โดยมีบางประเด็นที่ควรปรับปรุงเพิ่มเติมก่อนการเดินทางเพื่อให้เกิดความรัดกุมยิ่งขึ้น";
      } else if (finalScore >= 50) {
        label =
          "คะแนนอยู่ในระดับพอใช้ ควรทบทวนประเด็นที่ยังไม่ดำเนินการและข้อเสนอแนะจากระบบอย่างจริงจัง ก่อนอนุมัติให้เดินทาง";
      } else {
        label =
          "คะแนนอยู่ในระดับที่ต้องเร่งปรับปรุงอย่างเร่งด่วน ไม่ควรอนุมัติให้เดินทางจนกว่าจะดำเนินการตามข้อเสนอแนะและข้อกำหนดของระเบียบให้ครบถ้วน";
      }
      labelEl.textContent = label;
    }

    evaluateBtn.addEventListener("click", () => {
      if (!validateForm()) {
        return;
      }

      const riskResult = evaluateRisk();
      const complianceResult = evaluateCompliance();

      // คำนวณคะแนนรวมจาก 100 (ถ่วงน้ำหนักระหว่างความเสี่ยงกับความสอดคล้องระเบียบ)
      // ให้สัดส่วน 40% มาจากความเสี่ยง (ยิ่งเสี่ยงน้อยยิ่งได้คะแนนมาก) และ 60% จากความครบถ้วนตามระเบียบ
      const minRiskScore = 5;
      const maxRiskScore = 17;
      const riskRange = maxRiskScore - minRiskScore;
      let normalizedRisk = 0;
      if (riskRange > 0) {
        normalizedRisk =
          (maxRiskScore - riskResult.totalScore) / riskRange;
        if (normalizedRisk < 0) normalizedRisk = 0;
        if (normalizedRisk > 1) normalizedRisk = 1;
      }
      const riskComponent = normalizedRisk * 40;

      const complianceFraction =
        complianceResult.totalRelevant > 0
          ? complianceResult.done / complianceResult.totalRelevant
          : 0;
      const complianceComponent = complianceFraction * 60;

      const finalScore = Math.round(riskComponent + complianceComponent);

      updateScoreDisplay(finalScore);

      const reportText = buildReportText(
        riskResult,
        complianceResult,
        finalScore
      );
      document.getElementById("reportText").value = reportText;

      // เลื่อนไปหน้า Step 4 (อยู่แล้ว แต่เพื่อความแน่ใจ)
      currentStep = 4;
      updateStepView();
    });
  </script>
</body>
</html>
