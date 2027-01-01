<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dishna Health — دشنا هيلث</title>
  <link rel="icon" type="image/png" href="logo.png" />
  <style>
    :root {
      --bg: #f4f7f8;
      --card: #ffffff;
      --ink: #0f292e;
      --muted: #587075;
      --brand: #0d696b;
      --brand-dark: #0a383b;
      --border: #dce6e8;
      --ok: #15803d;
      --warn: #b45309;
      --urg: #b91c1c;
      --off: #475569;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;
      background: var(--bg);
      color: var(--ink);
    }
    header {
      background: var(--card);
      border-bottom: 1px solid var(--border);
      padding: 16px;
      text-align: center;
    }
    header img {
      height: 68px;
      width: auto;
      object-fit: contain;
      display: block;
      margin: 0 auto 8px;
    }
    header h1 { margin: 0; font-size: 22px; color: var(--brand-dark); }
    header p { margin: 4px 0 0; font-size: 13px; color: var(--brand); }

    .container { max-width: 980px; margin: 18px auto; padding: 0 14px 40px; }
    .tabs, .filters { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 14px; }
    button {
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--ink);
      padding: 8px 14px;
      border-radius: 10px;
      cursor: pointer;
      font-weight: 600;
    }
    button.active, button.primary {
      background: var(--brand);
      color: #fff;
      border-color: var(--brand);
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 14px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    .card-top { display: flex; gap: 12px; align-items: center; }
    .avatar {
      width: 64px;
      height: 64px;
      border-radius: 12px;
      object-fit: cover;
      border: 1px solid var(--border);
      background: #e9f2f3;
      flex-shrink: 0;
    }
    .badge {
      display: inline-block;
      font-size: 12px;
      padding: 3px 9px;
      border-radius: 999px;
      font-weight: 700;
    }
    .st-available { background: #dcfce7; color: var(--ok); }
    .st-delayed { background: #fef3c7; color: var(--warn); }
    .st-surgery { background: #fee2e2; color: var(--urg); }
    .st-closed { background: #e2e8f0; color: var(--off); }

    .panel {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      margin-bottom: 16px;
    }
    .row { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 10px; }
    label { display: block; font-size: 12px; color: var(--muted); margin-bottom: 4px; }
    input, select, textarea {
      width: 100%;
      padding: 9px 10px;
      border: 1px solid var(--border);
      border-radius: 9px;
      font-family: inherit;
    }
    .quick-days { display: flex; gap: 6px; margin-bottom: 6px; flex-wrap: wrap; }
    .hint { font-size: 12px; color: var(--brand-dark); margin-top: 6px; }
    .hidden { display: none; }
  </style>
</head>
<body>
  <header>
    <img src="logo.png" alt="Dishna Health Logo" onerror="this.style.display='none'" />
    <h1>Dishna Health</h1>
    <p>حجز ومواعيد العيادات ومعامل التحاليل — دشنا والقرى المجاورة</p>
  </header>

  <main class="container">
    <div class="tabs">
      <button id="tabEntities" class="active" onclick="switchTab('entities')">العيادات والمعامل</button>
      <button id="tabLabs" onclick="switchTab('labs')">فحص نتيجة تحليل</button>
      <button id="tabAdmin" onclick="switchTab('admin')">إدارة سريعة (محلي)</button>
    </div>

    <section id="sectionEntities">
      <div class="filters">
        <button class="active" onclick="setFilter('all', this)">الكل</button>
        <button onclick="setFilter('clinic', this)">العيادات</button>
        <button onclick="setFilter('lab', this)">معامل التحاليل</button>
      </div>
      <div id="cardsGrid" class="grid"></div>
    </section>

    <section id="sectionLabs" class="panel hidden">
      <h3>فحص جاهزية التحليل بكود الإيصال</h3>
      <div class="row">
        <div>
          <label for="receiptCode">كود الإيصال</label>
          <input id="receiptCode" placeholder="مثال: LAB-102" />
        </div>
        <div style="align-self: end;">
          <button class="primary" onclick="checkLabReceipt()">استعلام</button>
        </div>
      </div>
      <p id="labResult" class="hint"></p>
    </section>

    <section id="sectionAdmin" class="panel hidden">
      <h3>إضافة عيادة أو معمل (يُحفظ على جهازك)</h3>
      <div class="row">
        <div><label>الاسم</label><input id="newName" placeholder="د. أحمد محمود / معمل النور" /></div>
        <div>
          <label>النوع</label>
          <select id="newType">
            <option value="clinic">عيادة</option>
            <option value="lab">معمل تحاليل</option>
          </select>
        </div>
        <div><label>التخصص / الخدمة</label><input id="newSpec" placeholder="باطنة / تحاليل شاملة" /></div>
        <div><label>رابط أو اسم صورة الدكتور/المعمل</label><input id="newPhoto" placeholder="doctors/dr-ahmed.jpg" /></div>
        <div><label>رقم واتساب (بدون أصفار بادئة أو بصيغة دولية)</label><input id="newPhone" placeholder="2010xxxxxxxx" /></div>
        <div>
          <label>الحالة</label>
          <select id="newStatus">
            <option value="available">متاح</option>
            <option value="delayed">متأخر قليلاً</option>
            <option value="surgery">في العمليات الآن</option>
            <option value="closed">مغلق</option>
          </select>
        </div>
      </div>
      <div style="margin-top: 10px;">
        <label>ملاحظة الحالة (مثل: متوقع العودة بعد ساعتين)</label>
        <input id="newNote" placeholder="مثال: في العمليات — يُفضل الحجز ليوم آخر" />
      </div>
      <button class="primary" style="margin-top: 12px;" onclick="addEntity()">حفظ في القائمة</button>
    </section>

    <!-- نافذة الحجز بالتقويم الخفيف -->
    <section id="bookingPanel" class="panel hidden" style="margin-top: 18px;">
      <h3 id="bookingTitle">حجز موعد</h3>
      <div class="row">
        <div>
          <label for="patientName">اسم المريض</label>
          <input id="patientName" placeholder="الاسم الثلاثي" />
        </div>
        <div>
          <label for="bookingPeriod">الفترة المفضلة</label>
          <select id="bookingPeriod">
            <option value="صباحاً">صباحاً</option>
            <option value="مساءً">مساءً</option>
            <option value="أقرب دور متاح">أقرب دور متاح</option>
          </select>
        </div>
      </div>

      <div style="margin-top: 12px;">
        <label for="bookingDate">اختر اليوم المناسب</label>
        <div class="quick-days">
          <button type="button" onclick="setQuickDate(0)">اليوم</button>
          <button type="button" onclick="setQuickDate(1)">غداً</button>
          <button type="button" onclick="setQuickDate(2)">بعد غد</button>
        </div>
        <input type="date" id="bookingDate" onchange="updateDateHint()" />
        <div id="dateHint" class="hint"></div>
      </div>

      <div style="margin-top: 12px; display: flex; gap: 8px; flex-wrap: wrap;">
        <button class="primary" onclick="sendBookingWhatsApp()">إرسال الطلب عبر واتساب</button>
        <button onclick="closeBooking()">إغلاق</button>
      </div>
    </section>
  </main>

  <script>
    const STORAGE_KEY = 'dishna_health_entities_v1';
    const DEFAULT_AVATAR =
      'data:image/svg+xml;utf8,' +
      encodeURIComponent('<svg xmlns="http://www.w3.org/2000/svg" width="120" height="120"><rect width="120" height="120" fill="#e6f2f2"/><circle cx="60" cy="45" r="22" fill="#0d696b"/><path d="M22 108c4-22 22-34 38-34s34 12 38 34" fill="#0d696b"/></svg>');

    const INITIAL_ENTITIES = [
      {
        id: 'c1',
        name: 'د. محمود حسن',
        type: 'clinic',
        spec: 'باطنة وجهاز هضمي — دشنا',
        photo: 'doctors/dr-mahmoud.jpg',
        phone: '201000000000',
        status: 'surgery',
        note: 'في العمليات الآن — يُفضل اختيار غداً أو بعده',
        workingDays: [6, 0, 1, 2, 3]
      },
      {
        id: 'l1',
        name: 'معمل الدلتا للتحاليل',
        type: 'lab',
        spec: 'تحاليل شاملة وسحب منزلي محدود',
        photo: 'labs/delta-lab.jpg',
        phone: '201000000000',
        status: 'available',
        note: 'السحب من 8 ص حتى 10 م',
        workingDays: [6, 0, 1, 2, 3, 4]
      }
    ];

    const LAB_RECEIPTS = {
      'LAB-102': 'جاهزة للاستلام من فرع دشنا',
      'LAB-205': 'قيد المراجعة — متوقع جاهزيتها اليوم مساءً'
    };

    const STATUS_LABELS = {
      available: 'متاح الآن',
      delayed: 'تأخير بسيط',
      surgery: 'في العمليات الآن',
      closed: 'مغلق اليوم'
    };

    let entities = loadEntities();
    let currentFilter = 'all';
    let selectedEntity = null;

    function loadEntities() {
      try {
        const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
        return Array.isArray(saved) && saved.length ? saved : INITIAL_ENTITIES;
      } catch {
        return INITIAL_ENTITIES;
      }
    }

    function saveEntities() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(entities));
    }

    function switchTab(tab) {
      ['entities', 'labs', 'admin'].forEach((t) => {
        document.getElementById('section' + t[0].toUpperCase() + t.slice(1)).classList.toggle('hidden', t !== tab);
        document.getElementById('tab' + t[0].toUpperCase() + t.slice(1)).classList.toggle('active', t === tab);
      });
    }

    function setFilter(filter, btn) {
      currentFilter = filter;
      document.querySelectorAll('.filters button').forEach((b) => b.classList.remove('active'));
      btn.classList.add('active');
      renderCards();
    }
