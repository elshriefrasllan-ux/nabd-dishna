# nabd-dishna
 منصة حجز مواعيد وحالة أطباء مركز دشنا والقرى المجاورة.  
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>نبض دشنا — حجز ومواعيد الأطباء</title>
  <style>
    :root {
      --bg: #f4f7f5;
      --card: #ffffff;
      --primary: #0f766e;
      --primary-dark: #115e59;
      --text: #0f172a;
      --muted: #64748b;
      --ok: #15803d;
      --ok-bg: #dcfce7;
      --off: #b91c1c;
      --off-bg: #fee2e2;
      --border: #cbd5e1;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding: 16px; }
    .wrap { max-width: 820px; margin: 0 auto; }
    header { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 16px; margin-bottom: 14px; }
    h1 { margin: 0 0 4px; font-size: 22px; color: var(--primary); }
    .sub { margin: 0; color: var(--muted); font-size: 13px; }
    .tabs { display: flex; gap: 8px; margin-top: 12px; }
    .tab { flex: 1; padding: 10px; border-radius: 10px; border: 1px solid var(--border); background: #e2e8f0; color: var(--text); font-weight: 700; cursor: pointer; }
    .tab.active { background: var(--primary); color: #ffffff; border-color: var(--primary); }
    .card { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 14px; margin-bottom: 12px; }
    .row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; justify-content: space-between; }
    .badge { padding: 4px 10px; border-radius: 999px; font-size: 12px; font-weight: 700; }
    .ok { background: var(--ok-bg); color: var(--ok); }
    .off { background: var(--off-bg); color: var(--off); }
    input, select, button { padding: 10px 12px; border-radius: 10px; border: 1px solid var(--border); font-size: 14px; }
    input, select { width: 100%; background: #fff; color: var(--text); }
    .grid2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 10px; }
    button { background: var(--primary); color: #fff; border: none; font-weight: 700; cursor: pointer; }
    button.secondary { background: #e2e8f0; color: var(--text); }
    button.danger { background: var(--off); color: #fff; }
    .stats { display: flex; gap: 14px; font-size: 13px; color: var(--muted); margin: 10px 0; }
    .msg { padding: 10px 12px; border-radius: 10px; background: #ecfdf5; color: var(--primary-dark); font-size: 13px; margin-bottom: 10px; display: none; }
    .bookings { margin-top: 10px; border-top: 1px dashed var(--border); padding-top: 10px; font-size: 13px; }
    .modal-backdrop { position: fixed; inset: 0; background: rgba(15,23,42,.5); display: none; align-items: center; justify-content: center; padding: 16px; }
    .modal-backdrop.open { display: flex; }
    .modal { background: #fff; border-radius: 14px; padding: 16px; width: 100%; max-width: 420px; }
  </style>
</head>
<body>
<div class="wrap">
  <header>
    <h1>نبض دشنا</h1>
    <p class="sub">مواعيد وحجز أطباء مركز دشنا والقرى المجاورة</p>
    <div class="tabs">
      <button id="tabPatient" class="tab active" onclick="switchTab('patient')">واجهة المريض</button>
      <button id="tabAdmin" class="tab" onclick="switchTab('admin')">لوحة السكرتارية</button>
    </div>
  </header>

  <div id="flash" class="msg"></div>

  <section id="patientView">
    <div class="card">
      <div class="grid2">
        <input id="searchInput" placeholder="ابحث باسم الطبيب، التخصص، أو العنوان..." oninput="renderPatient()" />
        <select id="specFilter" onchange="renderPatient()">
          <option value="">كل التخصصات</option>
          <option value="باطنة">باطنة</option>
          <option value="أطفال">أطفال</option>
          <option value="عظام">عظام</option>
          <option value="نساء وتوليد">نساء وتوليد</option>
          <option value="أسنان">أسنان</option>
        </select>
      </div>
      <div class="stats" id="statsBar"></div>
    </div>
    <div id="doctorsList"></div>
  </section>

  <section id="adminView" style="display:none;">
    <div id="loginBox" class="card">
      <h3 style="margin-top:0;">دخول السكرتارية / الإدارة</h3>
      <div class="grid2">
        <select id="loginScope"></select>
        <input id="loginPass" type="password" placeholder="كلمة المرور (0000 للإدارة العامة، 1234 للعيادة)" />
      </div>
      <button style="margin-top:10px; width:100%;" onclick="login()">دخول</button>
    </div>

    <div id="panelBox" style="display:none;">
      <div class="card row">
        <div><strong id="panelTitle"></strong></div>
        <div class="row" style="gap:6px;">
          <button class="secondary" onclick="resetDefaults()">استعادة الافتراضي</button>
          <button class="secondary" onclick="logout()">خروج</button>
        </div>
      </div>

      <div id="addDoctorCard" class="card" style="display:none;">
        <h3 style="margin-top:0;">+ إضافة طبيب / عيادة جديدة</h3>
        <div class="grid2">
          <input id="newName" placeholder="اسم الطبيب (مثال: د. أحمد محمود)" />
          <select id="newSpec">
            <option value="باطنة">باطنة</option>
            <option value="أطفال">أطفال</option>
            <option value="عظام">عظام</option>
            <option value="نساء وتوليد">نساء وتوليد</option>
            <option value="أسنان">أسنان</option>
          </select>
          <input id="newAddr" placeholder="العنوان في دشنا" />
          <input id="newHours" placeholder="المواعيد (مثال: يومياً 5 م - 9 م)" />
          <input id="newPhone" placeholder="رقم واتساب (مثال: 201000000000)" />
          <input id="newPass" placeholder="كلمة مرور السكرتارية (افتراضي 1234)" />
        </div>
        <button style="margin-top:10px; width:100%;" onclick="addDoctor()">إضافة الطبيب</button>
      </div>

      <div id="adminDoctorsList"></div>
    </div>
  </section>
</div>

<div id="bookingModal" class="modal-backdrop">
  <div class="modal">
    <h3 id="modalTitle" style="margin-top:0;">حجز دور</h3>
    <div style="display:grid; gap:10px;">
      <input id="pName" placeholder="اسم المريض" />
      <input id="pPhone" placeholder="رقم الموبايل" />
      <input id="pVillage" placeholder="القرية / المنطقة (مثال: السمطا)" />
      <div class="row" style="justify-content:flex-end; gap:8px;">
        <button class="secondary" onclick="closeModal()">إلغاء</button>
        <button onclick="confirmBooking()">تأكيد الحجز</button>
      </div>
    </div>
  </div>
</div>

<script>
  const DEFAULT_DOCTORS = [
    { id: 'd1', name: 'د. محمود حسن', spec: 'باطنة', address: 'شارع المركز - دشنا', hours: 'السبت للأربعاء 5م - 9م', phone: '201000000001', pass: '1234', available: true, note: '' },
    { id: 'd2', name: 'د. سارة عبد الله', spec: 'أطفال', address: 'أمام المحطة - دشنا', hours: 'يومياً 4م - 8م', phone: '201000000002', pass: '1234', available: true, note: '' },
    { id: 'd3', name: 'د. كريم علي', spec: 'عظام', address: 'شارع بورسعيد - دشنا', hours: 'الأحد والخميس 6م - 10م', phone: '201000000003', pass: '1234', available: false, note: 'إجازة اليوم' }
  ];

  let memoryStore = { doctors: null, bookings: null };
  function readStore(key, fallback) {
    try {
      const raw = localStorage.getItem(key);
      if (!raw) return fallback;
      const parsed = JSON.parse(raw);
      return Array.isArray(parsed) ? parsed : fallback;
    } catch {
      return memoryStore[key] ?? fallback;
    }
  }
  function writeStore(key, val) {
    memoryStore[key] = val;
    try { localStorage.setItem(key, JSON.stringify(val)); } catch {}
  }

  let doctors = readStore('nabd_doctors', DEFAULT_DOCTORS);
  let bookings = readStore('nabd_bookings', []);
  let sessionScope = null;
  let bookingDocId = null;

  function saveAll() {
    writeStore('nabd_doctors', doctors);
    writeStore('nabd_bookings', bookings);
  }
  function resetDefaults() {
    doctors = DEFAULT_DOCTORS.map(d => ({ ...d }));
    saveAll();
    fillLoginScope();
    flash('تمت استعادة قائمة الأطباء الافتراضية');
    renderPatient();
    renderAdmin();
  }
  function flash(text) {
    const el = document.getElementById('flash');
    el.textContent = text;
    el.style.display = 'block';
    setTimeout(() => el.style.display = 'none', 3000);
  }
  function switchTab(tab) {
    document.getElementById('patientView').style.display = tab === 'patient' ? 'block' : 'none';
    document.getElementById('adminView').style.display = tab === 'admin' ? 'block' : 'none';
    document.getElementById('tabPatient').classList.toggle('active', tab === 'patient');
    document.getElementById('tabAdmin').classList.toggle('active', tab === 'admin');
    if (tab === 'admin') fillLoginScope();
    renderPatient();
    renderAdmin();
  }
  function fillLoginScope() {
    const sel = document.getElementById('loginScope');
    sel.innerHTML = `<option value="ALL">إدارة الكل (جميع العيادات)</option>` +
      doctors.map(d => `<option value="${d.id}">${d.name} (${d.spec})</option>`).join('');
  }
  function login() {
    const scope = document.getElementById('loginScope').value;
    const pass = document.getElementById('loginPass').value.trim();
    if (scope === 'ALL' && pass === '0000') {
      sessionScope = 'ALL';
    } else {
      const doc = doctors.find(d => d.id === scope);
      if (doc && pass === (doc.pass || '1234')) sessionScope = doc.id;
      else return flash('كلمة المرور غير صحيحة');
    }
    document.getElementById('loginBox').style.display = 'none';
    document.getElementById('panelBox').style.display = 'block';
    document.getElementById('addDoctorCard').style.display = sessionScope === 'ALL' ? 'block' : 'none';
    document.getElementById('panelTitle').textContent = sessionScope === 'ALL' ? 'لوحة الإدارة العامة' : 'لوحة عيادة محددة';
    renderAdmin();
  }
  function logout() {
    sessionScope = null;
    document.getElementById('loginPass').value = '';
    document.getElementById('loginBox').style.display = 'block';
    document.getElementById('panelBox').style.display = 'none';
  }
  function addDoctor() {
    const name = document.getElementById('newName').value.trim();
    if (!name) return flash('اكتب اسم الطبيب أولاً');
    doctors.unshift({
      id: 'd_' + Date.now(),
      name,
      spec: document.getElementById('newSpec').value,
      address: document.getElementById('newAddr').value.trim() || 'دشنا',
      hours: document.getElementById('newHours').value.trim() || 'حسب الجدول',
      phone: document.getElementById('newPhone').value.trim() || '201000000000',
      pass: document.getElementById('newPass').value.trim() || '1234',
      available: true,
      note: ''
    });
    saveAll();
    fillLoginScope();
    ['newName','newAddr','newHours','newPhone','newPass'].forEach(id => document.getElementById(id).value = '');
    flash('تمت إضافة الطبيب بنجاح');
    renderPatient();
    renderAdmin();
  }
  function saveDoctorDetails(id) {
    const d = doctors.find(x => x.id === id);
    if (!d) return;
    d.hours = document.getElementById('hours_' + id).value.trim() || d.hours;
    d.address = document.getElementById('addr_' + id).value.trim() || d.address;
    d.phone = document.getElementById('phone_' + id).value.trim() || d.phone;
    saveAll();
    flash('تم حفظ مواعيد وبيانات ' + d.name);
    renderPatient();
  }
  function deleteDoctor(id) {
    doctors = doctors.filter(d => d.id !== id);
    bookings = bookings.filter(b => b.docId !== id);
    saveAll();
    fillLoginScope();
    flash('تم حذف الطبيب');
    renderPatient();
    renderAdmin();
  }
  function toggleAvail(id) {
    const d = doctors.find(x => x.id === id);
    if (!d) return;
    d.available = !d.available;
    saveAll();
    renderPatient();
    renderAdmin();
  }
  function updateNote(id, note) {
    const d = doctors.find(x => x.id === id);
    if (!d) return;
    d.note = note;
    saveAll();
    renderPatient();
  }
  function openBooking(id) {
    bookingDocId = id;
    const d = doctors.find(x => x.id === id);
    document.getElementById('modalTitle').textContent = 'حجز دور عند ' + (d ? d.name : '');
    document.getElementById('bookingModal').classList.add('open');
  }
  function closeModal() {
    bookingDocId = null;
    document.getElementById('bookingModal').classList.remove('open');
  }
  function confirmBooking() {
    const name = document.getElementById('pName').value.trim();
    const phone = document.getElementById('pPhone').value.trim();
    const village = document.getElementById('pVillage').value.trim();
    if (!name || !phone) return flash('اكتب الاسم ورقم الموبايل');
    const docBookings = bookings.filter(b => b.docId === bookingDocId);
    bookings.push({ id: Date.now(), docId: bookingDocId, turn: docBookings.length + 1, name, phone, village });
    saveAll();
    ['pName','pPhone','pVillage'].forEach(id => document.getElementById(id).value = '');
    closeModal();
    flash('تم تسجيل حجزك بنجاح');
    renderPatient();
    renderAdmin();
  }
  function renderPatient() {
    const q = document.getElementById('searchInput').value.trim().toLowerCase();
    const spec = document.getElementById('specFilter').value;
    const availCount = doctors.filter(d => d.available).length;
    document.getElementById('statsBar').innerHTML =
      `<span>متاح اليوم: <strong>${availCount}</strong></span><span>إجازة اليوم: <strong>${doctors.length - availCount}</strong></span>`;
    const list = doctors.filter(d =>
      (!spec || d.spec === spec) &&
      (!q || `${d.name} ${d.spec} ${d.address}`.toLowerCase().includes(q))
    );
    document.getElementById('doctorsList').innerHTML = list.map(d => {
      const count = bookings.filter(b => b.docId === d.id).length;
      return `
        <div class="card">
          <div class="row">
            <div>
              <strong>${d.name}</strong> — <span style="color:var(--muted)">${d.spec}</span>
              <div class="sub">${d.address} | ${d.hours}</div>
              ${d.note ? `<div class="sub" style="color:var(--primary-dark);margin-top:4px;">تنبيه: ${d.note}</div>` : ''}
            </div>
            <span class="badge ${d.available ? 'ok' : 'off'}">${d.available ? 'متاح اليوم' : 'إجازة اليوم'}</span>
          </div>
          <div class="row" style="margin-top:10px;">
            <span class="sub">الحجوزات المسجلة: ${count}</span>
            <button ${d.available ? '' : 'disabled style="opacity:.5;cursor:not-allowed;"'} onclick="openBooking('${d.id}')">احجز دورك</button>
          </div>
        </div>`;
    }).join('') || '<div class="card sub">لا توجد نتائج مطابقة.</div>';
  }
  function renderAdmin() {
    if (!sessionScope) return;
    const list = sessionScope === 'ALL' ? doctors : doctors.filter(d => d.id === sessionScope);
    document.getElementById('adminDoctorsList').innerHTML = list.map(d => {
      const docBookings = bookings.filter(b => b.docId === d.id);
      return `
        <div class="card">
          <div class="row">
            <strong>${d.name} (${d.spec})</strong>
            <div class="row" style="gap:6px;">
              <button class="secondary" onclick="toggleAvail('${d.id}')">${d.available ? 'تحويل لإجازة' : 'تحويل لمتاح'}</button>
              ${sessionScope === 'ALL' ? `<button class="danger" onclick="deleteDoctor('${d.id}')">حذف</button>` : ''}
            </div>
          </div>
          <div class="grid2" style="margin-top:8px;">
            <input id="hours_${d.id}" value="${d.hours || ''}" placeholder="المواعيد" />
            <input id="addr_${d.id}" value="${d.address || ''}" placeholder="العنوان" />
            <input id="phone_${d.id}" value="${d.phone || ''}" placeholder="رقم واتساب" />
          </div>
          <button class="secondary" style="margin-top:8px;" onclick="saveDoctorDetails('${d.id}')">حفظ المواعيد والبيانات</button>
          <input style="margin-top:8px;" value="${d.note || ''}" placeholder="تنبيه لحظي للمرضى (مثال: تأخير 30 دقيقة)" onchange="updateNote('${d.id}', this.value)" />
          <div class="bookings">
            <strong>الحجوزات (${docBookings.length}):</strong>
            ${docBookings.map(b => `<div>دور #${b.turn} — ${b.name} (${b.phone}) ${b.village ? '- ' + b.village : ''}</div>`).join('') || '<div class="sub">لا يوجد حجوزات بعد.</div>'}
          </div>
        </div>`;
    }).join('');
  }
  renderPatient();
</script>
</body>
</html>
