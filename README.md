# chayhtml

<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HTML Runner</title>

<style>
:root {
  color-scheme: dark;
  --bg: #0b1020;
  --panel: #172238;
  --blue: #647eff;
  --muted: #a9b9df;
}

* {
  box-sizing: border-box;
}

html, body {
  margin: 0;
  min-height: 100%;
  font-family: Arial, sans-serif;
}

body {
  background: var(--bg);
  color: white;
}

/* GIAO DIỆN CHÍNH */
#home {
  width: min(900px, 92vw);
  margin: 7vh auto 30px;
}

h1 {
  font-size: clamp(32px, 6vw, 58px);
  margin: 0 0 24px;
}

.subtitle {
  font-size: clamp(18px, 3vw, 28px);
  margin: 0 0 35px;
}

/* KHUNG TẢI FILE */
.upload {
  border: 3px dashed #64769d;
  border-radius: 28px;
  background: var(--panel);
  padding: clamp(28px, 7vw, 70px) 18px;
  text-align: center;
}

.upload h2 {
  font-size: clamp(24px, 4vw, 38px);
  margin: 0 0 20px;
}

.upload p {
  font-size: clamp(16px, 2.5vw, 23px);
  color: #e0e7f7;
  margin: 0 0 28px;
}

/* NÚT */
button, .choose {
  display: inline-block;
  border: 0;
  border-radius: 13px;
  padding: 14px 22px;
  font-size: clamp(16px, 2.5vw, 21px);
  background: var(--blue);
  color: white;
  cursor: pointer;
}

button:active, .choose:active {
  transform: scale(0.97);
}

#file {
  display: none;
}

#filename {
  color: var(--muted);
  font-size: 18px;
  margin: 25px 0 0;
  overflow-wrap: anywhere;
}

#runArea {
  margin-top: 22px;
  text-align: center;
}

#run {
  display: none;
}

/* GIAO DIỆN CHẠY HTML */
#viewer {
  display: none;
  position: fixed;
  inset: 0;
  background: white;
  z-index: 5;
  flex-direction: column;
}

/* THANH NÚT RIÊNG */
.viewer-toolbar {
  flex: 0 0 auto;
  min-height: 54px;
  display: flex;
  align-items: center;
  padding: 8px 12px;
  background: #f1f3f7;
  border-bottom: 1px solid #d9deea;
}

/* NÚT CHỌN FILE KHÁC */
#back {
  padding: 10px 15px;
  border-radius: 10px;
  background: #26344d;
  color: white;
  font-size: 15px;
}

/* KHUNG HIỂN THỊ FILE */
#frame {
  display: block;
  flex: 1 1 auto;
  width: 100%;
  height: 0;
  min-height: 0;
  border: 0;
  background: white;
}

/* ĐIỆN THOẠI */
@media(max-width: 500px) {
  #home {
    margin-top: 9vh;
  }

  .upload {
    border-radius: 22px;
  }

  button, .choose {
    padding: 13px 17px;
  }
}
</style>
</head>

<body>

<!-- GIAO DIỆN CHỌN FILE -->
<main id="home">

  <h1>🚀 HTML Runner</h1>

  <p class="subtitle">
    Tải file HTML lên và chạy trực tiếp
  </p>

  <section class="upload">

    <h2>📁 Tải file HTML</h2>

    <p>
      Chọn một file HTML từ điện thoại hoặc máy tính
    </p>

    <label class="choose" for="file">
      Chọn file HTML
    </label>

    <input
      id="file"
      type="file"
      accept=".html,.htm,text/html"
    >

    <div id="filename">
      Chưa chọn file
    </div>

    <!-- NÚT CHẠY CHỈ HIỆN SAU KHI CHỌN FILE -->
    <div id="runArea">

      <button id="run" type="button">
        ▶ Chạy file
      </button>

    </div>
    <div class="copyright">
  © App được tạo bởi Hùng Phúc
    </div>

  </section>

</main>


<!-- GIAO DIỆN CHẠY FILE HTML -->
<section id="viewer">

  <!-- THANH NÚT KHÔNG CHE NỘI DUNG -->
  <div class="viewer-toolbar">

    <button id="back" type="button">
      ← Chọn file khác
    </button>

  </div>

  <!-- NỘI DUNG FILE HTML -->
  <iframe
    id="frame"
    title="Trang HTML đang chạy"
    sandbox="allow-scripts allow-forms allow-modals allow-popups">
  </iframe>

</section>


<script>

// LẤY CÁC PHẦN TỬ
const input = document.getElementById('file');

const filename = document.getElementById('filename');

const runButton = document.getElementById('run');

const home = document.getElementById('home');

const viewer = document.getElementById('viewer');

const frame = document.getElementById('frame');

let selectedHTML = '';


// ==========================
// CHỌN FILE HTML
// ==========================

input.addEventListener('change', () => {

  const file = input.files && input.files[0];

  if (!file) return;

  // KIỂM TRA ĐỊNH DẠNG
  if (
    !/\.(html|htm)$/i.test(file.name) &&
    file.type !== 'text/html'
  ) {

    alert('Vui lòng chọn file .html hoặc .htm');

    input.value = '';

    return;
  }

  const reader = new FileReader();

  reader.onload = () => {

    selectedHTML = String(reader.result || '');

    // HIỆN TÊN FILE
    filename.textContent = 'Đã chọn: ' + file.name;

    // HIỆN NÚT CHẠY
    runButton.style.display = 'inline-block';

  };

  reader.onerror = () => {

    alert('Không đọc được file. Vui lòng thử lại.');

  };

  reader.readAsText(file);

});


// ==========================
// CHẠY FILE HTML
// ==========================

runButton.addEventListener('click', () => {

  if (!selectedHTML) return;

  // NẠP HTML VÀO IFRAME
  frame.srcdoc = selectedHTML;

  // ẨN GIAO DIỆN CHỌN FILE
  home.style.display = 'none';

  // HIỆN GIAO DIỆN CHẠY FILE
  viewer.style.display = 'flex';

});


// ==========================
// QUAY LẠI CHỌN FILE KHÁC
// ==========================

document.getElementById('back').addEventListener('click', () => {

  // DỪNG FILE ĐANG CHẠY
  frame.srcdoc = '';

  // ẨN GIAO DIỆN CHẠY FILE
  viewer.style.display = 'none';

  // HIỆN LẠI GIAO DIỆN CHÍNH
  home.style.display = 'block';

});

</script>


</body>
</html>
