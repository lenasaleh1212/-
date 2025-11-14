<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>🎭 نادي المسرح المدرسي</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@400;600;700&display=swap');
    :root {
      --grad: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      --pinkviolet: linear-gradient(135deg, #ec4899, #8b5cf6);
    }
    body {
      font-family: 'Tajawal', sans-serif;
    }
    .gradient-bg {
      background: var(--grad);
    }
    .card {
      background: #fff;
      border-radius: 18px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
      padding: 20px;
    }
    .btn {
      border-radius: 9999px;
      font-weight: 700;
      padding: 0.6rem 1.1rem;
      transition: 0.15s;
    }
    .btn-primary {
      background: linear-gradient(135deg, #7c3aed, #9333ea);
      color: #fff;
    }
    .btn-ghost {
      background: #f3e8ff;
      color: #6d28d9;
    }
    .btn-danger {
      background: #fee2e2;
      color: #b91c1c;
    }
    .btn:hover {
      filter: brightness(1.05);
    }
    .hidden {
      display: none;
    }
    .thumb {
      width: 110px;
      height: 110px;
      object-fit: cover;
      border-radius: 12px;
      border: 1px solid #e5e7eb;
    }
    .tag-cover {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: #ede9fe;
      color: #5b21b6;
      border: 1px solid #ddd;
      border-radius: 9999px;
      padding: 2px 8px;
      font-size: 12px;
    }
    .toast {
      position: fixed;
      inset: 0;
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 60;
    }
    .toast.show {
      display: flex;
    }
    .toast .box {
      min-width: 260px;
      max-width: 90vw;
      background: #fff;
      color: #111;
      border-radius: 14px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.15);
      padding: 14px 18px;
      border-inline-start: 6px solid #10b981;
      transform: scale(0.96);
      opacity: 0;
      animation: pop 0.18s ease forwards;
    }
    .toast.error .box {
      border-inline-start-color: #ef4444;
    }
    @keyframes pop {
      to {
        transform: scale(1);
        opacity: 1;
      }
    }
    .modal {
      position: fixed;
      inset: 0;
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 70;
    }
    .modal.show {
      display: flex;
    }
    .modal::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(135deg, rgba(102, 126, 234, 0.9), rgba(118, 75, 162, 0.9));
      backdrop-filter: blur(2px);
    }
    .modal-box {
      position: relative;
      background: #fff;
      border-radius: 16px;
      max-width: min(92vw, 900px);
      max-height: 92vh;
      overflow: auto;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.25);
    }
    .modal-close {
      position: absolute;
      top: 10px;
      left: 10px;
      background: #fff;
      border: 1px solid #e5e7eb;
      border-radius: 10px;
      padding: 6px 10px;
    }
    .preview-media {
      display: block;
      max-width: min(90vw, 860px);
      max-height: 80vh;
      margin: auto;
      border-radius: 12px;
    }
    .confirm {
      position: fixed;
      inset: 0;
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 80;
    }
    .confirm.show {
      display: flex;
    }
    .confirm .panel {
      width: min(700px, 92vw);
      background: #fff;
      border-radius: 18px;
      overflow: hidden;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.25);
    }
    .confirm .head {
      background: var(--grad);
      color: #fff;
      padding: 14px 18px;
      font-weight: 700;
      display: flex;
      gap: 0.5rem;
      align-items: center;
      justify-content: center;
    }
    .confirm .body {
      padding: 16px 18px;
      text-align: center;
    }
    .confirm .actions {
      display: flex;
      gap: 10px;
      justify-content: center;
      padding: 0 18px 18px;
    }
    .btn-red {
      background: #fca5a5;
      color: #7f1d1d;
      border-radius: 9999px;
      padding: 0.6rem 1.25rem;
      font-weight: 700;
    }
    .btn-white {
      background: #fff;
      color: #111;
      border: 1px solid #e5e7eb;
      border-radius: 9999px;
      padding: 0.6rem 1.25rem;
      font-weight: 700;
    }
    .cover-box {
      background: var(--pinkviolet);
      height: 210px;
      border-radius: 16px;
      overflow: hidden;
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .cover-box--small {
      height: 180px;
    }
    .cover-media {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: 0;
      border: none;
      display: block;
    }
    .cover-iframe {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: 0;
/* 🎭 خلفية المسرح من بعد الهيدر */
main {
  position: relative;
  background: url(https://i.postimg.cc/fLGd4vB8/a53718df-0e02-45b7-9d0a-58b286679a43.jpg) no-repeat center center fixed;
  background-size: cover;
  background-attachment: fixed;
  min-height: 100vh;
  padding-top: 2rem;
  color: #fff;
}
    }
  </style>

  <!-- Firebase -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/12.4.0/firebase-app.js";
    import {
      getDatabase, ref as dbRefFn, set as dbSetFn, push as dbPushFn,
      onValue as dbOnValueFn, update as dbUpdateFn, get as dbGetFn, child as dbChildFn
    } from "https://www.gstatic.com/firebasejs/12.4.0/firebase-database.js";

    const firebaseConfig = {
      apiKey: "AIzaSyCSXUYSoZowcncA18p-VxwBN3fUomx5CjM",
      authDomain: "school-51056.firebaseapp.com",
      databaseURL: "https://school-51056-default-rtdb.asia-southeast1.firebasedatabase.app",
      projectId: "school-51056",
      storageBucket: "school-51056.firebasestorage.app",
      messagingSenderId: "253713760221",
      appId: "1:253713760221:web:f19421cb0730dd60b8c034"
    };

    const app = initializeApp(firebaseConfig);
    const database = getDatabase(app);

    window.firebaseDatabase = database;
    window.dbRef = dbRefFn;
    window.dbSet = dbSetFn;
    window.dbPush = dbPushFn;
    window.dbOnValue = dbOnValueFn;
    window.dbUpdate = dbUpdateFn;
    window.dbGet = dbGetFn;
    window.dbChild = dbChildFn;
  </script>
</head>
<body>

  <!-- Header -->
  <header class="gradient-bg text-white text-center py-7">
    <h1 class="text-3xl font-bold mb-1">🎭 نادي المسرح المدرسي</h1>
    <p class="text-white/95 text-base">إعداد الطالبات: ✨ زينة أحمد، سما محمد، سما أشرف، لينا عماد ✨</p>
  </header>

  <!-- تسجيل الدخول -->
  <section id="loginSection" class="flex justify-center py-10">
    <div class="card w-full max-w-md text-center">
      <h2 class="text-2xl font-bold mb-4 text-purple-700">تسجيل الدخول</h2>
      <div class="text-right space-y-3">
        <input id="username" type="text" placeholder="اسم المستخدم" class="w-full px-4 py-2 border rounded-lg">
        <input id="password" type="password" placeholder="كلمة المرور" class="w-full px-4 py-2 border rounded-lg">
        <button id="loginBtn" class="btn btn-primary w-full">دخول</button>
        <p id="loginError" class="hidden text-red-600 text-sm">❌ كلمة المرور غير صحيحة</p>
      </div>
    </div>
  </section>

  <!-- المحتوى -->
  <main id="mainArea" class="hidden"
  style="background-image:url('https://i.postimg.cc/fLGd4vB8/a53718df-0e02-45b7-9d0a-58b286679a43.jpg'); background-size:cover; background-attachment:fixed; background-position:center; min-height:100vh;">
    <nav class="bg-white shadow-md sticky top-0 z-40">
      <div class="container mx-auto px-4 py-4 flex flex-wrap justify-center gap-3">
        <button class="btn btn-ghost" data-nav="#upcoming">📢 العرض القادم</button>
        <button class="btn btn-ghost" data-nav="#archive">🎬 العروض السابقة</button>
        <button id="navParticipate" class="btn btn-ghost" data-nav="#participate">✨ شاركي معنا</button>
        <button id="navRequests" class="btn btn-ghost hidden" data-nav="#requests">📋 طلبات المشاركة</button>
        <button id="logoutBtn" class="btn btn-danger">🚪 تسجيل الخروج</button>
      </div>
    </nav>

    <div class="container mx-auto px-4 py-8">

      <!-- العرض القادم -->
      <section id="upcoming" class="space-y-6">
        <h2 class="text-3xl font-bold text-purple-700 text-center">📢 العرض القادم</h2>
        <div id="upcomingList" class="grid gap-4"></div>
        <p id="upcomingEmpty" class="text-center text-gray-500">لا توجد إعلانات حالياً.</p>

        <div id="upcomingAddWrap" class="hidden">
          <div class="text-center">
            <button id="toggleUpForm" class="btn btn-primary">➕ أضف إعلان</button>
          </div>

          <form id="upForm" class="card max-w-2xl mx-auto hidden mt-4 text-right">
            <div class="grid md:grid-cols-2 gap-4">
              <div><label class="block text-sm mb-1">اسم المسرحية</label>
                <input id="upTitle" type="text" required class="w-full px-3 py-2 border rounded-lg">
              </div>
              <div><label class="block text-sm mb-1">التاريخ</label>
                <input id="upDate" type="date" required class="w-full px-3 py-2 border rounded-lg">
              </div>
              <div><label class="block text-sm mb-1">الوقت</label>
                <input id="upTime" type="time" required class="w-full px-3 py-2 border rounded-lg">
              </div>
              <div><label class="block text-sm mb-1">المكان</label>
                <input id="upPlace" type="text" required class="w-full px-3 py-2 border rounded-lg" placeholder="قاعة المدرسة الكبرى">
              </div>
              <div class="md:col-span-2"><label class="block text-sm mb-1">الوصف</label>
                <textarea id="upDesc" rows="3" required class="w-full px-3 py-2 border rounded-lg"></textarea>
              </div>
              <div class="md:col-span-2">
                <label class="block text-sm mb-1">📸 صورة (رفع) أو 🎥 رابط فيديو</label>
                <div class="grid sm:grid-cols-2 gap-3">
                  <input id="upFiles" type="file" accept="image/*" multiple class="w-full px-3 py-2 border rounded-lg bg-white">
                  <input id="upVideoUrl" type="url" placeholder="رابط فيديو (YouTube/Drive/MP4)" class="w-full px-3 py-2 border rounded-lg">
                </div>
                <div class="mt-2 flex gap-2">
                  <button id="upAddUrl" type="button" class="btn btn-ghost">➕ إضافة الرابط للملفات</button>
                  <small class="text-gray-500">مسموح: mp4 / webm أو روابط يوتيوب/درايف</small>
                </div>
                <div id="upPick" class="mt-3 grid sm:grid-cols-2 gap-3"></div>
              </div>
            </div>
            <div class="mt-4 flex gap-2 justify-end">
              <button type="button" id="cancelUp" class="btn btn-ghost">إلغاء</button>
              <button type="submit" class="btn btn-primary">حفظ الإعلان</button>
            </div>
          </form>
        </div>
      </section>

      <hr class="my-10">

      <!-- العروض السابقة -->
      <section id="archive" class="space-y-6 hidden">
        <h2 class="text-3xl font-bold text-purple-700 text-center">🎬 أرشيف العروض السابقة</h2>
        <div id="archiveList" class="grid md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
        <p id="archiveEmpty" class="text-center text-gray-500">لا توجد عروض سابقة حالياً.</p>

        <div id="archiveAddWrap" class="hidden">
          <div class="text-center">
            <button id="toggleArForm" class="btn btn-primary">➕ أضف عرض سابق</button>
          </div>

          <form id="arForm" class="card max-w-2xl mx-auto hidden mt-4 text-right">
            <div class="grid md:grid-cols-2 gap-4">
              <div><label class="block text-sm mb-1">اسم العرض</label>
                <input id="arTitle" type="text" required class="w-full px-3 py-2 border rounded-lg">
              </div>
              <div><label class="block text-sm mb-1">التاريخ</label>
                <input id="arDate" type="date" required class="w-full px-3 py-2 border rounded-lg">
              </div>
              <div class="md:col-span-2"><label class="block text-sm mb-1">الوصف</label>
                <textarea id="arDesc" rows="3" required class="w-full px-3 py-2 border rounded-lg"></textarea>
              </div>
              <div class="md:col-span-2">
                <label class="block text-sm mb-1">📸 صورة (رفع) أو 🎥 رابط فيديو</label>
                <div class="grid sm:grid-cols-2 gap-3">
                  <input id="arFiles" type="file" accept="image/*" multiple class="w-full px-3 py-2 border rounded-lg bg-white">
                  <input id="arVideoUrl" type="url" placeholder="رابط فيديو (YouTube/Drive/MP4)" class="w-full px-3 py-2 border rounded-lg">
                </div>
                <div class="mt-2 flex gap-2">
                  <button id="arAddUrl" type="button" class="btn btn-ghost">➕ إضافة الرابط للملفات</button>
                  <small class="text-gray-500">مسموح: mp4 / webm أو روابط يوتيوب/درايف</small>
                </div>
                <div id="arPick" class="mt-3 grid sm:grid-cols-2 gap-3"></div>
              </div>
            </div>
            <div class="mt-4 flex gap-2 justify-end">
              <button type="button" id="cancelAr" class="btn btn-ghost">إلغاء</button>
              <button type="submit" class="btn btn-primary">حفظ العرض</button>
            </div>
          </form>
        </div>
      </section>

      <hr class="my-10">

      <!-- شاركي معنا (للزائرة) -->
      <section id="participate" class="hidden">
        <div class="max-w-2xl mx-auto card">
          <h2 class="text-2xl font-bold text-center mb-6 text-purple-700">✨ شاركي معنا</h2>
          <form id="partForm" class="space-y-4 text-right">
            <input id="pName" type="text" placeholder="الاسم الكامل" required class="w-full px-4 py-2 border rounded-lg">
            <select id="pStage" required class="w-full px-4 py-2 border rounded-lg">
              <option value="">اختاري المرحلة الدراسية</option>
              <option>أول متوسط</option><option>ثاني متوسط</option><option>ثالث متوسط</option>
              <option>أول ثانوي</option><option>ثاني ثانوي</option><option>ثالث ثانوي</option>
            </select>
            <select id="pRole" required class="w-full px-4 py-2 border rounded-lg">
              <option value="">اختاري نوع المشاركة</option>
              <option>🎭 التمثيل</option><option>🎨 الديكور</option><option>🎵 الموسيقى</option>
              <option>🎬 الإخراج</option><option>👗 الأزياء</option><option>💡 الإضاءة</option>
            </select>
            <textarea id="pNotes" rows="3" placeholder="ملاحظات إضافية (اختياري)" class="w-full px-4 py-2 border rounded-lg"></textarea>
            <button class="btn btn-primary w-full">إرسال الطلب</button>
          </form>
        </div>
      </section>

      <!-- طلبات المشاركة -->
      <section id="requests" class="hidden">
        <h2 class="text-3xl font-bold text-purple-700 text-center mb-6">📋 طلبات المشاركة</h2>
        <div id="reqList" class="grid md:grid-cols-2 gap-4"></div>
        <p id="reqEmpty" class="text-center text-gray-500">لا توجد طلبات حتى الآن.</p>
      </section>

    </div>
  </main>

  <!-- Toast -->
  <div id="toast" class="toast"><div class="box text-center text-sm font-semibold"></div></div>

  <!-- Preview Modal -->
  <div id="previewModal" class="modal">
    <div class="modal-box p-4">
      <button id="previewClose" class="modal-close">إغلاق ✖</button>
      <div id="previewInner" class="p-2"></div>
    </div>
  </div>

  <!-- Edit Modal -->
  <div id="editModal" class="modal">
    <div class="modal-box p-5">
      <button id="editClose" class="modal-close">إغلاق ✖</button>
      <h3 class="text-xl font-bold text-purple-700 mb-3">✏ تعديل</h3>
      <form id="editForm" class="space-y-3 text-right">
        <div class="grid md:grid-cols-2 gap-3">
          <div><label class="block text-sm mb-1">الاسم</label>
            <input id="eTitle" type="text" class="w-full px-3 py-2 border rounded-lg" required>
          </div>
          <div><label class="block text-sm mb-1">التاريخ</label>
            <input id="eDate" type="date" class="w-full px-3 py-2 border rounded-lg" required>
          </div>
        </div>
        <div><label class="block text-sm mb-1">الوصف</label>
          <textarea id="eDesc" rows="3" class="w-full px-3 py-2 border rounded-lg" required></textarea>
        </div>
        <div><label class="block text-sm mb-1">الملفات الحالية</label>
          <div id="eFilesList" class="grid sm:grid-cols-2 gap-3"></div>
        </div>
        <div class="grid sm:grid-cols-2 gap-3">
          <input id="eImgFiles" type="file" accept="image/*" multiple class="w-full px-3 py-2 border rounded-lg bg-white">
          <div class="flex gap-2">
            <input id="eVideoUrl" type="url" placeholder="رابط فيديو (YouTube/Drive/MP4)" class="w-full px-3 py-2 border rounded-lg">
            <button id="eAddUrl" type="button" class="btn btn-ghost">➕</button>
          </div>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" id="eCancel" class="btn btn-ghost">إلغاء</button>
          <button type="submit" class="btn btn-primary">حفظ التعديلات</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Confirm -->
  <div id="confirm" class="confirm">
    <div class="panel">
      <div id="confirmHead" class="head">🔔 تأكيد</div>
      <div id="confirmMsg" class="body">هل أنتِ متأكدة؟</div>
      <div class="actions">
        <button id="confirmYes" class="btn-red">نعم</button>
        <button id="confirmNo" class="btn-white">إلغاء</button>
      </div>
    </div>
  </div>

  <script>
    document.addEventListener('DOMContentLoaded', () => {
      /* ===== Helpers ===== */
      const $ = (s, r = document) => r.querySelector(s);
      const $$ = (s, r = document) => [...r.querySelectorAll(s)];
      const esc = (s) => String(s ?? '').replace(/[&<>\"']/g, m => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[m]));
      const db = window.firebaseDatabase;

      /* ===== عناصر ===== */
      const els = {
        loginSection: $('#loginSection'),
        mainArea: $('#mainArea'),
        loginBtn: $('#loginBtn'),
        loginError: $('#loginError'),
        navParticipate: $('#navParticipate'),
        navRequests: $('#navRequests'),
        logoutBtn: $('#logoutBtn'),
        up: $('#upcoming'),
        ar: $('#archive'),
        part: $('#participate'),
        req: $('#requests'),
        upAddWrap: $('#upcomingAddWrap'),
        arAddWrap: $('#archiveAddWrap'),
        upList: $('#upcomingList'),
        upEmpty: $('#upcomingEmpty'),
        arList: $('#archiveList'),
        arEmpty: $('#archiveEmpty'),
        reqList: $('#reqList'),
        reqEmpty: $('#reqEmpty'),
        upForm: $('#upForm'),
        arForm: $('#arForm'),
        upPick: $('#upPick'),
        arPick: $('#arPick'),
        previewModal: $('#previewModal'),
        previewInner: $('#previewInner'),
        previewClose: $('#previewClose'),
        toast: $('#toast'),
        confirm: $('#confirm'),
        confirmHead: $('#confirmHead'),
        confirmMsg: $('#confirmMsg'),
        confirmYes: $('#confirmYes'),
        confirmNo: $('#confirmNo'),
        editModal: $('#editModal'),
        editForm: $('#editForm'),
        eTitle: $('#eTitle'),
        eDate: $('#eDate'),
        eDesc: $('#eDesc'),
        eFilesList: $('#eFilesList'),
        eImgFiles: $('#eImgFiles'),
        eVideoUrl: $('#eVideoUrl'),
        eAddUrl: $('#eAddUrl'),
        eCancel: $('#eCancel'),
        editClose: $('#editClose')
      };

      let ROLE = null; // 'visitor' | 'member'
      let editCtx = null;

      /* ===== Toast ===== */
      let toastTimer = null;
      function toast(msg, type = 'success') {
        clearTimeout(toastTimer);
        els.toast.classList.remove('error');
        els.toast.classList.add('show');
        if (type === 'error') els.toast.classList.add('error');
        els.toast.querySelector('.box').textContent = msg;
        toastTimer = setTimeout(() => els.toast.classList.remove('show', 'error'), 2000);
      }

      /* ===== Confirm ===== */
      let confirmHandler = null;
      function confirmBar({ icon = '🔔', title = 'تأكيد', message = 'هل أنتِ متأكدة؟', yesText = 'نعم', onYes = () => {} }) {
        els.confirmHead.textContent = ${icon} ${title};
        els.confirmMsg.textContent = message;
        els.confirmYes.textContent = yesText;
        confirmHandler = onYes;
        els.confirm.classList.add('show');
      }
      els.confirmNo.addEventListener('click', () => els.confirm.classList.remove('show'));
      els.confirmYes.addEventListener('click', () => {
        els.confirm.classList.remove('show');
        if (typeof confirmHandler === 'function') confirmHandler();
      });

      /* ===== ملفات & روابط ===== */
      function readImagesAsDataUrls(fileList) {
        const files = [...fileList];
        const ok = files.filter(f => /^image\//.test(f.type));
        return Promise.all(ok.map(f => new Promise((res, rej) => {
          const fr = new FileReader();
          fr.onload = () => res({ name: f.name, type: 'image', src: fr.result });
          fr.onerror = rej;
          fr.readAsDataURL(f);
        })));
      }
      function normalizeVideoUrl(url) {
        try {
          const u = new URL(url);
          if (u.hostname.includes('youtu.be')) {
            const id = u.pathname.slice(1);
            return { type: 'youtube', id, embed: https://www.youtube.com/embed/${id} };
          }
          if (u.hostname.includes('youtube.com')) {
            const id = u.searchParams.get('v');
            if (id) return { type: 'youtube', id, embed: https://www.youtube.com/embed/${id} };
            if (u.pathname.includes('/embed/')) return { type: 'youtube', embed: u.href };
          }
          return { type: 'direct', src: u.href };
        } catch {
          return null;
        }
      }

      /* ===== غلاف ===== */
      function coverBlockHTML(m, small = false) {
        const hCls = small ? 'cover-box cover-box--small' : 'cover-box';
        if (!m) return <div class="${hCls}"><div class="text-7xl">🎭</div></div>;
        if (m.type === 'image') {
          return <div class="${hCls}"><img src="${m.src}" class="cover-media" alt=""></div>;
        }
        if (m.kind === 'youtube') {
          return <div class="${hCls}"><iframe class="cover-iframe" src="${m.embed}" allowfullscreen title="YouTube"></iframe></div>;
        }
        return <div class="${hCls}"><video class="cover-media" controls><source src="${m.src}" type="video/mp4"></video></div>;
      }

      function mediaThumbHTML(m) {
        if (m.type === 'image') return <img src="${m.src}" class="thumb" alt="">;
        if (m.kind === 'youtube') return <iframe class="thumb" src="${m.embed}" title="YouTube" allowfullscreen></iframe>;
        return <video class="thumb" muted><source src="${m.src}"></video>;
      }

      /* ===== تفاعلات Firebase ===== */
      function subscribeInteractions(section, id, root) {
        try {
          const nodeRef = window.dbRef(db, interactions/${section}/${id});
          window.dbOnValue(nodeRef, (snap) => {
            const val = snap.val() || {};
            const likes = val.likes || {};
            const comments = val.comments || {};
            const likeSpan = root.querySelector(.like-count-${section}-${id});
            const commentSpan = root.querySelector(.comment-count-${section}-${id});
            if (likeSpan) likeSpan.textContent = Object.keys(likes).length;
            if (commentSpan) commentSpan.textContent = Object.keys(comments).length;

            const list = root.querySelector(.comments-list-${section}-${id});
            if (list) {
              list.innerHTML = Object.entries(comments).map(([k, c]) => `
                <div class="mb-2 text-right">
                  <strong>${esc(c.user)}</strong>
                  <div>${esc(c.text)}</div>
                  <small class="text-xs text-gray-500">${esc(c.date)}</small>
                </div>
              `).join('');
            }
          });
        } catch (e) {
          console.error(e);
        }
      }

      async function toggleLike(section, id) {
        const user = ($('#username').value || '').trim();
        if (!user) { toast('رجاءً اكتبي اسم المستخدم أعلى الصفحة', 'error'); return; }
        const likeRef = window.dbRef(db, interactions/${section}/${id}/likes/${user});
        try {
          const snap = await window.dbGet(likeRef);
          await window.dbSet(likeRef, snap.exists() ? null : true);
        } catch (e) {
          toast('خطأ أثناء تحديث الإعجاب', 'error');
        }
      }

      async function sendComment(section, id, text) {
        const user = ($('#username').value || '').trim() || 'زائرة';
        if (!text || !text.trim()) { toast('اكتبي تعليقاً أولاً', 'error'); return; }
        const commentsRef = window.dbRef(db, interactions/${section}/${id}/comments);
        try {
          await window.dbPush(commentsRef, { user, text: text.trim(), date: new Date().toLocaleString('ar-SA') });
        } catch (e) {
          toast('خطأ أثناء التعليق', 'error');
        }
      }

      /* ===== تنقل ===== */
      $$('[data-nav]').forEach(b => b.addEventListener('click', () => {
        const t = b.getAttribute('data-nav');
        $$('main section').forEach(s => s.classList.add('hidden'));
        $(t).classList.remove('hidden');
        if (t === '#requests' && ROLE === 'member') renderRequests();
      }));

      /* ===== تحقق اسم المستخدم + حفظ الدخول ===== */
      const nameRegex = /^[A-Za-z\u0600-\u06FF\s]+$/u;
      function saveAuth(role, username) {
        localStorage.setItem('auth_role', role);
        localStorage.setItem('auth_username', username);
      }
      function readAuth() {
        return { role: localStorage.getItem('auth_role'), username: localStorage.getItem('auth_username') };
      }
      function clearAuth() {
        localStorage.removeItem('auth_role');
        localStorage.removeItem('auth_username');
      }

      // دخول
      $('#loginBtn').addEventListener('click', () => {
        const uname = ($('#username').value || '').trim();
        const pass = ($('#password').value || '').trim();

        if (!uname) { toast('ادخلي اسم المستخدم', 'error'); return; }
        if (!nameRegex.test(uname)) { toast('اسم المستخدم يقبل العربي والإنجليزي والمسافات فقط', 'error'); return; }

        if (pass === 'visitor123') { ROLE = 'visitor'; }
        else if (pass === 'theatre123') { ROLE = 'member'; }
        else { els.loginError.classList.remove('hidden'); return; }

        els.loginError.classList.add('hidden');
        saveAuth(ROLE, uname);
        afterLogin();
        toast('🎉 تم تسجيل الدخول');
      });

      // خروج
      $('#logoutBtn').addEventListener('click', () => {
        confirmBar({
          icon: '🚪',
          title: 'تأكيد تسجيل الخروج',
          message: 'هل أنت متأكدة من تسجيل الخروج؟',
          yesText: 'نعم، خروج',
          onYes: () => {
            ROLE = null;
            clearAuth();
            els.mainArea.classList.add('hidden');
            els.loginSection.classList.remove('hidden');
            $('#password').value = '';
            toast('👋 تم تسجيل الخروج');
          }
        });
      });

      // دخول تلقائي
      (function autoLogin() {
        const { role, username } = readAuth();
        if (role && username) {
          $('#username').value = username;
          ROLE = role;
          afterLogin(true);
        }
      })();

      function afterLogin(silent = false) {
        els.loginSection.classList.add('hidden');
        els.mainArea.classList.remove('hidden');
        if (ROLE === 'visitor') {
          els.navParticipate.classList.remove('hidden');
          els.navRequests.classList.add('hidden');
          els.upAddWrap.classList.add('hidden');
          els.arAddWrap.classList.add('hidden');
        } else {
          els.navParticipate.classList.add('hidden');
          els.navRequests.classList.remove('hidden');
          els.upAddWrap.classList.remove('hidden');
          els.arAddWrap.classList.remove('hidden');
        }
        showOnly('#upcoming');
        renderUpcoming();
        renderArchive();
        if (!silent) toast('✅ تم التحميل');
      }

      function showOnly(sel) {
        $$('main section').forEach(s => s.classList.add('hidden'));
        $(sel).classList.remove('hidden');
      }

      /* ===== الإعلان القادم ===== */
      const upState = { files: [], cover: 0 };
      $('#toggleUpForm').addEventListener('click', () => els.upForm.classList.toggle('hidden'));
      $('#cancelUp').addEventListener('click', () => resetUpForm());
      $('#upFiles').addEventListener('change', async (e) => {
        const imgs = await readImagesAsDataUrls(e.target.files);
        upState.files.push(...imgs);
        renderChooser(els.upPick, upState.files, upState.cover, (i) => {
          upState.cover = i;
          renderChooser(els.upPick, upState.files, upState.cover, () => {}, rm);
        }, rm);
        function rm(i) {
          upState.files.splice(i, 1);
          if (upState.cover >= upState.files.length) upState.cover = 0;
          renderChooser(els.upPick, upState.files, upState.cover, () => {}, rm);
        }
        e.target.value = '';
      });
      $('#upAddUrl').addEventListener('click', () => {
        const val = $('#upVideoUrl').value.trim();
        if (!val) return;
        const info = normalizeVideoUrl(val);
        if (!info) { toast('الرابط غير صالح', 'error'); return; }
        if (info.type === 'youtube') upState.files.push({ type: 'video', kind: 'youtube', embed: info.embed, src: info.embed });
        else upState.files.push({ type: 'video', kind: 'direct', src: info.src });
        $('#upVideoUrl').value = '';
        renderChooser(els.upPick, upState.files, upState.cover, (i) => {
          upState.cover = i;
          renderChooser(els.upPick, upState.files, upState.cover, () => {}, rm);
        }, rm);
        function rm(i) {
          upState.files.splice(i, 1);
          if (upState.cover >= upState.files.length) upState.cover = 0;
          renderChooser(els.upPick, upState.files, upState.cover, () => {}, rm);
        }
      });
      els.upForm.addEventListener('submit', async (e) => {
        e.preventDefault();
        if (ROLE !== 'member') return;
        const item = {
          title: $('#upTitle').value.trim(),
          date: $('#upDate').value,
          time: $('#upTime').value,
          place: $('#upPlace').value.trim(),
          desc: $('#upDesc').value.trim(),
          media: [...upState.files],
          cover: upState.files.length ? upState.cover : 0
        };
        if (!item.title || !item.date || !item.time || !item.place || !item.desc) {
          toast('أكملي كل الحقول', 'error');
          return;
        }
        const newRef = window.dbPush(window.dbRef(db, 'upcoming_items'));
        await window.dbSet(newRef, item);
        resetUpForm();
        renderUpcoming();
        toast('✅ تم إضافة الإعلان!');
      });
      function resetUpForm() {
        els.upForm.classList.add('hidden');
        els.upForm.reset();
        $('#upFiles').value = '';
        $('#upVideoUrl').value = '';
        upState.files = [];
        upState.cover = 0;
        els.upPick.innerHTML = '';
      }
      function renderChooser(container, files, coverIndex, onSetCover, onRemove) {
        container.innerHTML = files.length ? '' : '<div class="text-gray-500 text-sm">لا توجد ملفات مُختارة بعد.</div>';
        files.forEach((m, i) => {
          const card = document.createElement('div');
          card.className = 'card text-center';
          card.innerHTML = `
            ${mediaThumbHTML(m)}
            <div class="mt-2 flex gap-2 justify-center text-xs">
              <button class="text-purple-700 hover:underline" data-cover="${i}">🎞 غلاف</button>
              <button class="text-red-600 hover:underline" data-remove="${i}">حذف</button>
              ${i === coverIndex ? '<span class="tag-cover">✅ الغلاف</span>' : ''}
            </div>`;
          container.appendChild(card);
        });
        $$('[data-cover]', container).forEach(b => b.addEventListener('click', () => onSetCover(+b.getAttribute('data-cover'))));
        $$('[data-remove]', container).forEach(b => b.addEventListener('click', () => onRemove(+b.getAttribute('data-remove'))));
      }

      function setupInteractionControls(root, section, id) {
        const likeBtn = root.querySelector(.like-btn-${section}-${id});
        const commentToggle = root.querySelector(.comment-toggle-${section}-${id});
        const shareBtn = root.querySelector(.share-btn-${section}-${id});
        const commentBox = root.querySelector(.comment-box-${section}-${id});
        const sendBtn = root.querySelector(.send-comment-${section}-${id});
        const commentInput = root.querySelector(.comment-input-${section}-${id});

        if (likeBtn) likeBtn.addEventListener('click', async () => { await toggleLike(section, id); });
        if (commentToggle) commentToggle.addEventListener('click', () => { if (commentBox) commentBox.classList.toggle('hidden'); });
        if (shareBtn) shareBtn.addEventListener('click', async () => {
          try {
            const link = location.href.split('#')[0] + #${section}-${id};
            await navigator.clipboard.writeText(link);
            toast('✅ تم نسخ الرابط');
          } catch {
            toast('فشل نسخ الرابط', 'error');
          }
        });
        if (sendBtn) sendBtn.addEventListener('click', async () => {
          const txt = (commentInput.value || '');
          if (!txt.trim()) { toast('اكتبي تعليقاً', 'error'); return; }
          await sendComment(section, id, txt);
          commentInput.value = '';
        });
        subscribeInteractions(section, id, root);
      }

      async function renderUpcoming() {
        const upRef = window.dbRef(db, 'upcoming_items');
        const snapshot = await window.dbGet(upRef);
        const data = snapshot.val() ? Object.entries(snapshot.val()).map(([id, item]) => ({ id, ...item })) : [];
        els.upList.innerHTML = '';
        if (!data.length) {
          els.upEmpty.classList.remove('hidden');
          return;
        }
        els.upEmpty.classList.add('hidden');
        data.forEach((it) => {
          const cover = (it.media && it.media.length) ? it.media[Math.min(it.cover || 0, it.media.length - 1)] : null;
          const c = document.createElement('div');
          c.className = 'card text-right';
          c.innerHTML = `
            <div class="grid md:grid-cols-2 gap-4 items-center">
              ${coverBlockHTML(cover, false)}
              <div>
                <h3 class="text-2xl font-bold text-purple-700 mb-1">✨ ${esc(it.title)}</h3>
                <p class="text-sm text-gray-600 mb-1">📅 ${esc(it.date)} &nbsp; ⏰ ${esc(it.time)} &nbsp; 📍 ${esc(it.place)}</p>
                <p class="text-gray-700 mb-3">${esc(it.desc)}</p>
                ${it.media?.length ? `<div class="grid grid-cols-3 gap-3 mb-2">
                  ${it.media.map((m, mIdx) => `
                    <div class="text-center">
                      <a href="#" data-preview data-type="${m.type}" data-src="${m.kind === 'youtube' ? m.embed : m.src}" data-kind="${m.kind || ''}">
                        ${mediaThumbHTML(m)}
                      </a>
                      ${ROLE === 'member' ? `<div class="mt-1 flex gap-2 justify-center text-xs">
                        <button class="text-purple-700 hover:underline" data-make-cover-up="${it.id}:${mIdx}">🎞 غلاف</button>
                        <button class="text-red-600 hover:underline" data-del-up-media="${it.id}:${mIdx}">حذف</button>
                      </div>` : ''}
                    </div>`).join('')}
                </div>` : ''}

                <div class="mt-3 flex items-center gap-2">
                  <button class="btn btn-ghost like-btn-upcoming-${it.id}" data-section="upcoming" data-id="${it.id}">👍 <span class="ml-1 like-count-upcoming-${it.id}">0</span></button>
                  <button class="btn btn-ghost comment-toggle-upcoming-${it.id}" data-section="upcoming" data-id="${it.id}">💬 <span class="ml-1 comment-count-upcoming-${it.id}">0</span></button>
                  <button class="btn btn-ghost share-btn-upcoming-${it.id}" data-section="upcoming" data-id="${it.id}">🔗 مشاركة</button>
                </div>

                <div class="card mt-2 hidden comment-box-upcoming-${it.id}" data-section="upcoming" data-id="${it.id}">
                  <div class="comments-list-upcoming-${it.id}"></div>
                  <div class="mt-2 flex gap-2">
                    <input class="w-full px-3 py-2 border rounded-lg comment-input-upcoming-${it.id}" placeholder="اكتبي تعليقاً...">
                    <button class="btn btn-primary send-comment-upcoming-${it.id}" data-section="upcoming" data-id="${it.id}">إرسال</button>
                  </div>
                </div>

                ${ROLE === 'member' ? `
                  <div class="flex gap-4 mt-3">
                    <button class="text-purple-700 hover:underline" data-edit-up="${it.id}">✏ تعديل</button>
                    <button class="text-red-600 hover:underline" data-del-up="${it.id}">🗑 حذف الإعلان</button>
                  </div>` : ''}
              </div>
            </div>`;
          els.upList.appendChild(c);

          $$('[data-del-up]', c).forEach(b => b.addEventListener('click', () => {
            confirmBar({
              icon: '🗑',
              title: 'تأكيد الحذف',
              message: 'هل أنت متأكدة من حذف الإعلان؟',
              yesText: 'نعم، حذف',
              onYes: async () => {
                await window.dbSet(window.dbRef(db, upcoming_items/${it.id}), null);
                renderUpcoming();
                toast('🗑 تم حذف الإعلان', 'error');
              }
            });
          }));
          $$('[data-edit-up]', c).forEach(b => b.addEventListener('click', () => openEdit('up', it.id)));
          $$('[data-del-up-media]', c).forEach(b => b.addEventListener('click', () => {
            const [ci, mi] = b.getAttribute('data-del-up-media').split(':');
            confirmBar({
              icon: '🗑',
              title: 'تأكيد الحذف',
              message: 'حذف هذا الملف من الإعلان؟',
              yesText: 'نعم، حذف',
              onYes: async () => {
                const itemRef = window.dbRef(db, upcoming_items/${ci});
                const snapshot = await window.dbGet(itemRef);
                const item = snapshot.val();
                item.media.splice(mi, 1);
                if (item.cover >= item.media.length) item.cover = 0;
                await window.dbSet(itemRef, item);
                renderUpcoming();
                toast('🗑 تم حذف الملف', 'error');
              }
            });
          }));
          $$('[data-make-cover-up]', c).forEach(b => b.addEventListener('click', () => {
            const [ci, mi] = b.getAttribute('data-make-cover-up').split(':');
            const itemRef = window.dbRef(db, upcoming_items/${ci});
            window.dbUpdate(itemRef, { cover: +mi });
            renderUpcoming();
            toast('🎞 تم تعيين الغلاف');
          }));
          $$('[data-preview]', c).forEach(a => a.addEventListener('click', (ev) => {
            ev.preventDefault();
            openPreview(a.getAttribute('data-src'), a.getAttribute('data-type'), a.getAttribute('data-kind'));
          }));

          setupInteractionControls(c, 'upcoming', it.id);
        });
      }

      /* ===== الأرشيف ===== */
      const arState = { files: [], cover: 0 };
      $('#toggleArForm').addEventListener('click', () => els.arForm.classList.toggle('hidden'));
      $('#cancelAr').addEventListener('click', () => resetArForm());
      $('#arFiles').addEventListener('change', async (e) => {
        const imgs = await readImagesAsDataUrls(e.target.files);
        arState.files.push(...imgs);
        renderChooser(els.arPick, arState.files, arState.cover, (i) => {
          arState.cover = i;
          renderChooser(els.arPick, arState.files, arState.cover, () => {}, rm);
        }, rm);
        function rm(i) {
          arState.files.splice(i, 1);
          if (arState.cover >= arState.files.length) arState.cover = 0;
          renderChooser(els.arPick, arState.files, arState.cover, () => {}, rm);
        }
        e.target.value = '';
      });
      $('#arAddUrl').addEventListener('click', () => {
        const val = $('#arVideoUrl').value.trim();
        if (!val) return;
        const info = normalizeVideoUrl(val);
        if (!info) { toast('الرابط غير صالح', 'error'); return; }
        if (info.type === 'youtube') arState.files.push({ type: 'video', kind: 'youtube', embed: info.embed, src: info.embed });
        else arState.files.push({ type: 'video', kind: 'direct', src: info.src });
        $('#arVideoUrl').value = '';
        renderChooser(els.arPick, arState.files, arState.cover, (i) => {
          arState.cover = i;
          renderChooser(els.arPick, arState.files, arState.cover, () => {}, rm);
        }, rm);
        function rm(i) {
          arState.files.splice(i, 1);
          if (arState.cover >= arState.files.length) arState.cover = 0;
          renderChooser(els.arPick, arState.files, arState.cover, () => {}, rm);
        }
      });
      els.arForm.addEventListener('submit', async (e) => {
        e.preventDefault();
        if (ROLE !== 'member') return;
        const item = {
          title: $('#arTitle').value.trim(),
          date: $('#arDate').value,
          desc: $('#arDesc').value.trim(),
          media: [...arState.files],
          cover: arState.files.length ? arState.cover : 0
        };
        if (!item.title || !item.date || !item.desc) {
          toast('أكملي كل الحقول', 'error');
          return;
        }
        const newRef = window.dbPush(window.dbRef(db, 'archive_items'));
        await window.dbSet(newRef, item);
        resetArForm();
        renderArchive();
        toast('✅ تم إضافة العرض!');
      });
      function resetArForm() {
        els.arForm.classList.add('hidden');
        els.arForm.reset();
        $('#arFiles').value = '';
        $('#arVideoUrl').value = '';
        arState.files = [];
        arState.cover = 0;
        els.arPick.innerHTML = '';
      }

      async function renderArchive() {
        const arRef = window.dbRef(db, 'archive_items');
        const snapshot = await window.dbGet(arRef);
        const data = snapshot.val() ? Object.entries(snapshot.val()).map(([id, item]) => ({ id, ...item })) : [];
        els.arList.innerHTML = '';
        if (!data.length) {
          els.arEmpty.classList.remove('hidden');
          return;
        }
        els.arEmpty.classList.add('hidden');
        data.forEach((it) => {
          const cover = (it.media && it.media.length) ? it.media[Math.min(it.cover || 0, it.media.length - 1)] : null;
          const c = document.createElement('div');
          c.className = 'card text-right';
          c.innerHTML = `
            ${coverBlockHTML(cover, true)}
            <h3 class="text-lg font-bold text-purple-700 mt-3">${esc(it.title)}</h3>
            <p class="text-sm text-gray-600 mb-1">📅 ${esc(it.date)}</p>
            <p class="text-gray-700 mb-3">${esc(it.desc)}</p>
            ${it.media?.length ? `<div class="grid grid-cols-3 gap-3 mb-2">
              ${it.media.map((m, mIdx) => `
                <div class="text-center">
                  <a href="#" data-preview data-type="${m.type}" data-src="${m.kind === 'youtube' ? m.embed : m.src}" data-kind="${m.kind || ''}">
                    ${mediaThumbHTML(m)}
                  </a>
                  ${ROLE === 'member' ? `<div class="mt-1 flex gap-2 justify-center text-xs">
                    <button class="text-purple-700 hover:underline" data-make-cover-ar="${it.id}:${mIdx}">🎞 غلاف</button>
                    <button class="text-red-600 hover:underline" data-del-ar-media="${it.id}:${mIdx}">حذف</button>
                  </div>` : ''}
                </div>`).join('')}
            </div>` : ''}

            <div class="mt-3 flex items-center gap-2">
              <button class="btn btn-ghost like-btn-archive-${it.id}" data-section="archive" data-id="${it.id}">👍 <span class="ml-1 like-count-archive-${it.id}">0</span></button>
              <button class="btn btn-ghost comment-toggle-archive-${it.id}" data-section="archive" data-id="${it.id}">💬 <span class="ml-1 comment-count-archive-${it.id}">0</span></button>
              <button class="btn btn-ghost share-btn-archive-${it.id}" data-section="archive" data-id="${it.id}">🔗 مشاركة</button>
            </div>

            <div class="card mt-2 hidden comment-box-archive-${it.id}" data-section="archive" data-id="${it.id}">
              <div class="comments-list-archive-${it.id}"></div>
              <div class="mt-2 flex gap-2">
                <input class="w-full px-3 py-2 border rounded-lg comment-input-archive-${it.id}" placeholder="اكتبي تعليقاً...">
                <button class="btn btn-primary send-comment-archive-${it.id}" data-section="archive" data-id="${it.id}">إرسال</button>
              </div>
            </div>

            ${ROLE === 'member' ? `
              <div class="mt-2 flex gap-3">
                <button class="text-purple-700 hover:underline" data-edit-ar="${it.id}">✏ تعديل</button>
                <button class="text-red-600 hover:underline" data-del-ar="${it.id}">🗑 حذف العرض</button>
              </div>` : ''}
          `;
          els.arList.appendChild(c);

          $$('[data-del-ar]', c).forEach(b => b.addEventListener('click', () => {
            confirmBar({
              icon: '🗑',
              title: 'تأكيد الحذف',
              message: 'هل أنت متأكدة من حذف العرض؟',
              yesText: 'نعم، حذف',
              onYes: async () => {
                await window.dbSet(window.dbRef(db, archive_items/${it.id}), null);
                renderArchive();
                toast('🗑 تم حذف العرض', 'error');
              }
            });
          }));
          $$('[data-edit-ar]', c).forEach(b => b.addEventListener('click', () => openEdit('ar', it.id)));
          $$('[data-del-ar-media]', c).forEach(b => b.addEventListener('click', () => {
            const [ci, mi] = b.getAttribute('data-del-ar-media').split(':');
            confirmBar({
              icon: '🗑',
              title: 'تأكيد الحذف',
              message: 'حذف هذا الملف من العرض؟',
              yesText: 'نعم، حذف',
              onYes: async () => {
                const itemRef = window.dbRef(db, archive_items/${ci});
                const snapshot = await window.dbGet(itemRef);
                const item = snapshot.val();
                item.media.splice(mi, 1);
                if (item.cover >= item.media.length) item.cover = 0;
                await window.dbSet(itemRef, item);
                renderArchive();
                toast('🗑 تم حذف الملف', 'error');
              }
            });
          }));
          $$('[data-make-cover-ar]', c).forEach(b => b.addEventListener('click', () => {
            const [ci, mi] = b.getAttribute('data-make-cover-ar').split(':');
            const itemRef = window.dbRef(db, archive_items/${ci});
            window.dbUpdate(itemRef, { cover: +mi });
            renderArchive();
            toast('🎞 تم تعيين الغلاف');
          }));
          $$('[data-preview]', c).forEach(a => a.addEventListener('click', (ev) => {
            ev.preventDefault();
            openPreview(a.getAttribute('data-src'), a.getAttribute('data-type'), a.getAttribute('data-kind'));
          }));

          setupInteractionControls(c, 'archive', it.id);
        });
      }

      /* ===== شاركي معنا / الطلبات ===== */
      $('#partForm').addEventListener('submit', async (e) => {
        e.preventDefault();
        const item = {
          name: $('#pName').value.trim(),
          stage: $('#pStage').value,
          role: $('#pRole').value,
          notes: $('#pNotes').value.trim(),
          date: new Date().toLocaleDateString('ar-SA')
        };
        if (!item.name || !item.stage || !item.role) {
          toast('أكملي البيانات', 'error');
          return;
        }
        const newRef = window.dbPush(window.dbRef(db, 'requests_items'));
        await window.dbSet(newRef, item);
        e.target.reset();
        toast('✅ تم إرسال الطلب!');
      });

      async function renderRequests() {
        const reqRef = window.dbRef(db, 'requests_items');
        const snapshot = await window.dbGet(reqRef);
        const data = snapshot.val() ? Object.entries(snapshot.val()).map(([id, item]) => ({ id, ...item })) : [];
        els.reqList.innerHTML = '';
        if (!data.length) {
          els.reqEmpty.classList.remove('hidden');
          return;
        }
        els.reqEmpty.classList.add('hidden');
        data.forEach((it) => {
          const c = document.createElement('div');
          c.className = 'card text-right';
          c.innerHTML = `
            <h3 class="font-bold text-purple-700 text-lg mb-1">${esc(it.name)}</h3>
            <p><strong>📘 المرحلة:</strong> ${esc(it.stage)}</p>
            <p><strong>🎭 المشاركة:</strong> ${esc(it.role)}</p>
            <p><strong>🗒 الملاحظات:</strong> ${it.notes ? esc(it.notes) : '—'}</p>
            <p class="text-sm text-gray-500 mt-2"><strong>📅 التاريخ:</strong> ${esc(it.date)}</p>
            ${ROLE === 'member' ? <div class="mt-2"><button class="text-red-600 hover:underline" data-del-req="${it.id}">🗑 حذف الطلب</button></div> : ''}
          `;
          els.reqList.appendChild(c);
        });
        $$('[data-del-req]', els.reqList).forEach(b => b.addEventListener('click', () => {
          const id = b.getAttribute('data-del-req');
          confirmBar({
            icon: '🗑',
            title: 'تأكيد الحذف',
            message: 'هل أنت متأكدة من حذف الطلب؟',
            yesText: 'نعم، حذف',
            onYes: async () => {
              await window.dbSet(window.dbRef(db, requests_items/${id}), null);
              renderRequests();
              toast('🗑 تم حذف الطلب', 'error');
            }
          });
        }));
      }

      /* ===== المعاينة والتعديل ===== */
      function openPreview(src, type, kind) {
        const inner = (type === 'image')
          ? <img class="preview-media" src="${src}" alt="preview">
          : (kind === 'youtube'
            ? <iframe class="preview-media" src="${src}" title="YouTube" allowfullscreen></iframe>
            : <video class="preview-media" controls><source src="${src}" type="video/mp4"></video>);
        $('#previewInner').innerHTML = inner;
        $('#previewModal').classList.add('show');
      }
      $('#previewClose').addEventListener('click', () => $('#previewModal').classList.remove('show'));
      $('#previewModal').addEventListener('click', (e) => {
        if (e.target === $('#previewModal')) $('#previewModal').classList.remove('show');
      });

      function openEdit(kind, id) {
        if (ROLE !== 'member') return;
        const ref = window.dbRef(db, ${kind === 'up' ? 'upcoming_items' : 'archive_items'}/${id});
        window.dbGet(ref).then((snapshot) => {
          editCtx = { kind, id, temp: JSON.parse(JSON.stringify(snapshot.val())) };
          $('#eTitle').value = editCtx.temp.title || '';
          $('#eDate').value = editCtx.temp.date || '';
          $('#eDesc').value = editCtx.temp.desc || '';
          $('#eImgFiles').value = '';
          $('#eVideoUrl').value = '';
          renderEditFiles();
          els.editModal.classList.add('show');
        });
      }

      function renderEditFiles() {
        const box = els.eFilesList;
        box.innerHTML = '';
        if (!editCtx.temp.media?.length) {
          box.innerHTML = '<div class="text-gray-500">لا توجد ملفات حالياً.</div>';
          return;
        }
        editCtx.temp.media.forEach((m, i) => {
          const row = document.createElement('div');
          row.className = 'card text-center';
          row.innerHTML = `
            ${mediaThumbHTML(m)}
            <div class="mt-2 flex gap-2 justify-center text-xs">
              <button class="text-purple-700 hover:underline" data-set-cover="${i}">🎞 غلاف</button>
              <button class="text-red-600 hover:underline" data-rm="${i}">حذف</button>
              ${i === editCtx.temp.cover ? '<span class="tag-cover">✅ الغلاف</span>' : ''}
            </div>`;
          box.appendChild(row);
        });
        $$('[data-set-cover]', box).forEach(b => b.addEventListener('click', () => {
          editCtx.temp.cover = +b.getAttribute('data-set-cover');
          renderEditFiles();
        }));
        $$('[data-rm]', box).forEach(b => b.addEventListener('click', () => {
          const i = +b.getAttribute('data-rm');
          editCtx.temp.media.splice(i, 1);
          if (editCtx.temp.cover >= editCtx.temp.media.length) editCtx.temp.cover = 0;
          renderEditFiles();
        }));
      }
      $('#eImgFiles').addEventListener('change', async () => {
        if (!$('#eImgFiles').files.length) return;
        const added = await readImagesAsDataUrls($('#eImgFiles').files);
        editCtx.temp.media.push(...added);
        $('#eImgFiles').value = '';
        renderEditFiles();
      });
      $('#eAddUrl').addEventListener('click', () => {
        const val = $('#eVideoUrl').value.trim();
        if (!val) return;
        const info = normalizeVideoUrl(val);
        if (!info) { toast('الرابط غير صالح', 'error'); return; }
        if (info.type === 'youtube') {
          editCtx.temp.media.push({ type: 'video', kind: 'youtube', embed: info.embed, src: info.embed });
        } else {
          editCtx.temp.media.push({ type: 'video', kind: 'direct', src: info.src });
        }
        $('#eVideoUrl').value = '';
        renderEditFiles();
      });
      $('#eCancel').addEventListener('click', () => els.editModal.classList.remove('show'));
      $('#editClose').addEventListener('click', () => els.editModal.classList.remove('show'));
      $('#editForm').addEventListener('submit', async (e) => {
        e.preventDefault();
        editCtx.temp.title = $('#eTitle').value.trim();
        editCtx.temp.date = $('#eDate').value;
        editCtx.temp.desc = $('#eDesc').value.trim();
        if (!editCtx.temp.title || !editCtx.temp.date || !editCtx.temp.desc) {
          toast('أكملي البيانات', 'error');
          return;
        }
        const ref = window.dbRef(db, ${editCtx.kind === 'up' ? 'upcoming_items' : 'archive_items'}/${editCtx.id});
        await window.dbSet(ref, editCtx.temp);
        els.editModal.classList.remove('show');
        (editCtx.kind === 'up' ? renderUpcoming : renderArchive)();
        toast('✅ تم حفظ التعديلات!');
      });
    });
  </script>
</body>
</html>
