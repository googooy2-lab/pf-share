<!doctype html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>แชร์การ์ดรายงาน Pf</title>
<script src="https://static.line-scdn.net/liff/edge/2/sdk.js"></script>
<style>
  body{font-family:sans-serif;text-align:center;padding:32px 16px;color:#1F2937}
  button{background:#0B2F5B;color:#fff;border:0;border-radius:8px;padding:14px 28px;font-size:16px}
  button:disabled{opacity:.4}
</style>
</head>
<body>
<h3>แชร์การ์ดรายงานมาลาเรีย (Pf)</h3>
<p id="status">กำลังโหลด...</p>
<button id="btn" disabled>เลือกผู้รับ</button>
<script>
const LIFF_ID = '2013402780-VST00UQe';
const API_URL = 'https://script.google.com/macros/s/AKfycbzoaySMkzcdmEBkjLESkb-W9h6hMJtSreMs-1e2OQp08ROMglTSocOwTVuMk1NhY8Ud/exec';
const $ = id => document.getElementById(id);
let card = null;

window.onCard = data => {
  card = data;
  $('status').textContent = card ? card.altText : 'ไม่พบข้อมูล หรือลิงก์หมดอายุ';
  $('btn').disabled = !card;
};

liff.init({ liffId: LIFF_ID }).then(() => {
  if (!liff.isLoggedIn()) return liff.login({ redirectUri: location.href });
  const id = new URLSearchParams(location.search).get('id') || '';
  const script = document.createElement('script');
  script.src = API_URL + '?callback=onCard&share=' + encodeURIComponent(id);
  script.onerror = () => $('status').textContent = 'โหลดข้อมูลไม่สำเร็จ';
  document.body.appendChild(script);
}).catch(e => $('status').textContent = 'เปิดไม่สำเร็จ: ' + e.message);

$('btn').onclick = async () => {
  if (!liff.isApiAvailable('shareTargetPicker')) {
    $('status').textContent = 'ยังแชร์ไม่ได้ กรุณาตรวจว่าเปิด Share target picker แล้ว';
    return;
  }
  try {
    const result = await liff.shareTargetPicker([card]);
    if (result) $('status').textContent = 'ส่งแล้ว';
  } catch (e) {
    $('status').textContent = 'ส่งไม่สำเร็จ: ' + e.message;
  }
};
</script>
</body>
</html>
