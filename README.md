<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>OCR & Crop Ảnh</title>
  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@4.0.2/dist/tesseract.min.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
  <style>
    body {
      font-family: sans-serif;
      margin: 10px;
      font-size: 18px;
    }
    #canvasWrapper {
      position: relative;
      border: 1px solid #ccc;
      overflow: hidden;
      touch-action: none;
    }
    #canvas {
      width: 100%;
      user-select: none;
    }
    .box {
      position: absolute;
      border: 2px dashed red;
      background: rgba(255, 0, 0, 0.1);
      resize: both;
      overflow: auto;
    }
    #output {
      white-space: pre-wrap;
      background: #f1f1f1;
      padding: 1rem;
      min-height: 100px;
      margin-top: 10px;
      font-size: 18px;
      border: 1px solid #ccc;
    }
  </style>
</head>
<body class="bg-white text-gray-900 p-4">

  <h2 class="text-2xl font-bold mb-4">📷 OCR & Cắt Ảnh</h2>

  <input type="file" accept="image/*" onchange="loadImage(event)" class="mb-4 p-2 border rounded w-full" />

  <div class="grid grid-cols-2 sm:grid-cols-3 gap-2 mb-4">
    <button onclick="drawBox('ocr')" class="bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded">🔴 Vẽ vùng OCR</button>
    <button onclick="doOCR()" class="bg-blue-600 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">🔍 OCR</button>
    <button onclick="drawBox('crop')" class="bg-green-500 hover:bg-green-600 text-white font-bold py-2 px-4 rounded">🟢 Vẽ vùng Crop</button>
    <button onclick="cropImage()" class="bg-green-500 hover:bg-green-600 text-white font-bold py-2 px-4 rounded">✂️ Crop</button>
    <button onclick="clearBoxes()" class="bg-gray-500 hover:bg-gray-600 text-white font-bold py-2 px-4 rounded">🧹 Xoá vùng</button> 
    <button onclick="rotate()" class="bg-yellow-500 hover:bg-yellow-600 text-white font-bold py-2 px-4 rounded">🔄 Xoay ảnh</button>   
    <button onclick="clearImage()" class="bg-black hover:bg-gray-800 text-white font-bold py-2 px-4 rounded">❌ Xoá ảnh</button>
    <button onclick="pasteImage()" class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-2 px-4 rounded">📋 Dán ảnh</button>
    <button onclick="zoom = Math.min(zoom + 0.1, 5); updateCanvas(); clearBoxes();" class="bg-purple-500 hover:bg-purple-600 text-white font-bold py-2 px-4 rounded">🔍 +</button>
    <button onclick="zoom = Math.max(zoom - 0.1, 0.2); updateCanvas(); clearBoxes();" class="bg-purple-500 hover:bg-purple-600 text-white font-bold py-2 px-4 rounded">🔍 -</button>
    <button onclick="copyOCRResult()" class="mt-2 bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded">
    📋 Sao chép kết quả
    </button>


  </div>

  <select id="lang" class="mb-4 p-2 border rounded w-full">
    <option value="vie+eng+chi_sim+kor">🇻🇳+🇬🇧+🇨🇳+🇰🇷</option>
    <option value="eng">English</option>
    <option value="vie">Tiếng Việt</option>
    <option value="chi_sim">中文</option>
    <option value="kor">한국어</option>
  </select>

<div id="canvasWrapper" style="position: relative; border: 1px solid #ccc; overflow: auto; resize: both; width: 400px; height: 300px;">
  <canvas id="canvas"></canvas>
</div>


<div id="output">💬 Kết quả OCR...</div>
<button onclick="copyOCRResult()" class="mt-2 bg-blue-500 hover:bg-blue-600 text-white font-bold py-2 px-4 rounded">
  📋 Sao chép kết quả
</button>
<script>
  const canvas = document.getElementById("canvas");
  const ctx = canvas.getContext("2d");
  const wrapper = document.getElementById("canvasWrapper");
  const output = document.getElementById("output");
  let img = new Image();
  let rotation = 0;
  let zoom = 1; // tỷ lệ phóng to/thu nhỏ
  let currentBox = null;
  let boxes = { ocr: null, crop: null };

const resizeObserver = new ResizeObserver(entries => {
  for (let entry of entries) {
    const width = entry.contentRect.width;
    const height = entry.contentRect.height;

    canvas.width = width;
    canvas.height = height;

    if (img.width && img.height) {
      zoom = Math.min(width / img.width, height / img.height);
    } else {
      zoom = 1;
    }

    updateCanvas();
  }
});
resizeObserver.observe(wrapper);


function loadImage(e) {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = function(evt) {
    img.onload = function () {
      rotation = 0;
      // Tự động scale ảnh vừa khung hiển thị
      zoom = Math.min(wrapper.clientWidth / img.width, wrapper.clientHeight / img.height);
      updateCanvas();
      clearBoxes();
    };
    img.src = evt.target.result;
  };
  reader.readAsDataURL(file);
}


// Sự kiện zoom bằng con lăn chuột
wrapper.addEventListener("wheel", function(e) {
  e.preventDefault();
  if (e.deltaY < 0) {
    zoom = Math.min(zoom + 0.1, 5); // phóng to tối đa 5x
  } else {
    zoom = Math.max(zoom - 0.1, 0.2); // thu nhỏ tối thiểu 0.2x
  }
  updateCanvas();
  clearBoxes(); // Xoá vùng chọn khi zoom
});

function updateCanvas() {
  ctx.save();
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.translate(canvas.width / 2, canvas.height / 2);
  ctx.rotate(rotation * Math.PI / 180);

  const drawWidth = img.width * zoom;
  const drawHeight = img.height * zoom;

  ctx.drawImage(img, -drawWidth / 2, -drawHeight / 2, drawWidth, drawHeight);
  ctx.restore();
}



  function drawBox(type) {
    wrapper.onpointerdown = function (e) {
      if (boxes[type]) return;
      const rect = wrapper.getBoundingClientRect();
      const startX = e.clientX - rect.left;
      const startY = e.clientY - rect.top;

      const box = document.createElement("div");
      box.className = "box";
      box.style.left = startX + "px";
      box.style.top = startY + "px";
      box.style.width = "1px";
      box.style.height = "1px";
      box.style.borderColor = type === "ocr" ? "red" : "green";

      wrapper.appendChild(box);
      currentBox = box;
      boxes[type] = box;

      function move(ev) {
        const currX = ev.clientX - rect.left;
        const currY = ev.clientY - rect.top;
        const w = currX - startX;
        const h = currY - startY;
        box.style.width = Math.abs(w) + "px";
        box.style.height = Math.abs(h) + "px";
        box.style.left = (w >= 0 ? startX : currX) + "px";
        box.style.top = (h >= 0 ? startY : currY) + "px";
      }

      function up() {
        wrapper.onpointermove = null;
        wrapper.onpointerup = null;
        currentBox = null;
      }

      wrapper.onpointermove = move;
      wrapper.onpointerup = up;
    };
  }

  function clearBoxes() {
    for (let key in boxes) {
      if (boxes[key]) boxes[key].remove();
      boxes[key] = null;
    }
  }

  function rotate() {
    if (!img.src) return;
    rotation = (rotation + 90) % 360;
    updateCanvas();
    clearBoxes();
  }

  function cropImage() {
    if (!boxes.crop) {
      alert("Chưa chọn vùng Crop.");
      return;
    }
    const { sx, sy, sw, sh } = getBoxPixels(boxes.crop);
    const temp = document.createElement("canvas");
    temp.width = sw;
    temp.height = sh;
    temp.getContext("2d").drawImage(canvas, sx, sy, sw, sh, 0, 0, sw, sh);
    img.src = temp.toDataURL();
    img.onload = () => {
      rotation = 0;
      updateCanvas();
      clearBoxes();
    };
  }


function doOCR() {
  if (!boxes.ocr) {
    alert("Chưa chọn vùng OCR.");
    return;
  }

  const { sx, sy, sw, sh } = getBoxPixels(boxes.ocr);
  const temp = document.createElement("canvas");
  temp.width = sw;
  temp.height = sh;
  temp.getContext("2d").drawImage(canvas, sx, sy, sw, sh, 0, 0, sw, sh);

  const lang = document.getElementById("lang").value;
  output.innerText = "🕐 Đang nhận dạng...";

  Tesseract.recognize(temp, lang, { preserve_interword_spaces: 1 })
    .then(({ data }) => {
      if (data && data.words && data.words.length > 0) {
        let rows = [];
        let currentRow = [];
        let lastTop = null;

        // Nhóm các từ thành hàng dựa trên tọa độ Y
        data.words.forEach(w => {
          if (lastTop === null) lastTop = w.bbox.y0;
          if (Math.abs(w.bbox.y0 - lastTop) > 15) {
            rows.push(currentRow);
            currentRow = [];
            lastTop = w.bbox.y0;
          }
          currentRow.push(w.text);
        });
        if (currentRow.length) rows.push(currentRow);

        // Chuyển dữ liệu thành bảng HTML
        let html = "<table border='1' style='border-collapse:collapse;width:100%;'>";
        rows.forEach(r => {
          html += "<tr>";
          r.forEach(c => {
            html += `<td style="padding:5px;">${c}</td>`;
          });
          html += "</tr>";
        });
        html += "</table>";

        output.innerHTML = html;
      } else {
        output.innerText = "⚠️ Không có văn bản nào.";
      }
    })
    .catch(err => {
      console.error(err);
      output.innerText = "❌ Lỗi OCR.";
    });
}


  function getBoxPixels(box) {
    const wrapperRect = wrapper.getBoundingClientRect();
    const boxRect = box.getBoundingClientRect();
    const scaleX = canvas.width / wrapperRect.width;
    const scaleY = canvas.height / wrapperRect.height;
    return {
      sx: (boxRect.left - wrapperRect.left) * scaleX,
      sy: (boxRect.top - wrapperRect.top) * scaleY,
      sw: box.offsetWidth * scaleX,
      sh: box.offsetHeight * scaleY
    };
  }
function clearImage() {
  // Xoá ảnh
  img.src = "";
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // Xoá vùng OCR & crop
  clearBoxes();

  // Reset input file
  const fileInput = document.querySelector('input[type="file"]');
  if (fileInput) {
    fileInput.value = "";
  }

  // Xoá kết quả OCR
  output.innerText = "💬 Kết quả OCR...";
}

async function pasteImage() {
  try {
    // Kiểm tra trình duyệt có hỗ trợ Clipboard API không
    if (!navigator.clipboard || !navigator.clipboard.read) {
      alert("Trình duyệt không hỗ trợ dán ảnh trực tiếp. Vui lòng dùng Ctrl+V hoặc trình duyệt khác.");
      return;
    }

    const items = await navigator.clipboard.read();
    for (const item of items) {
      for (const type of item.types) {
        if (type.startsWith("image/")) {
          const blob = await item.getType(type);
          const reader = new FileReader();
          reader.onload = function(evt) {
            const pastedImage = new Image();
            pastedImage.onload = function () {
              img = pastedImage;
              rotation = 0;
              updateCanvas();
            };
            pastedImage.src = evt.target.result;
          };
          reader.readAsDataURL(blob);
          return;
        }
      }
    }

    alert("Clipboard không chứa ảnh.");
  } catch (err) {
    console.error("Lỗi dán ảnh:", err);
    alert("Không thể truy cập clipboard. Vui lòng cho phép trình duyệt truy cập clipboard.");
  }
}


// ✅ TÍNH NĂNG MỚI: DÁN ẢNH TỪ CLIPBOARD VÀ HIỂN THỊ TRÊN CANVAS
document.addEventListener('paste', function (event) {
  const items = (event.clipboardData || window.clipboardData)?.items;
  if (!items) return;

  for (let i = 0; i < items.length; i++) {
    const item = items[i];
    if (item.type.indexOf("image") !== -1) {
      const file = item.getAsFile();
      const reader = new FileReader();
      reader.onload = function (evt) {
        const pastedImage = new Image();
        pastedImage.onload = function () {
          img = pastedImage;         // Gán vào biến img toàn cục
          rotation = 0;
          updateCanvas();
          clearBoxes();
        };
        pastedImage.src = evt.target.result;
      };
      reader.readAsDataURL(file);
    }
  }
});

function copyOCRResult() {
  let cleanText = "";

  const table = output.querySelector("table");
  if (table) {
    const rows = table.querySelectorAll("tr");
    rows.forEach(row => {
      const cells = row.querySelectorAll("td");
      let rowText = Array.from(cells)
        .map(cell => cell.innerText.trim())
        .filter(text => text.length > 0)
        .join(" ");
      cleanText += rowText + "\n";
    });
  } else {
    // Nếu không phải bảng, fallback dùng innerText
    cleanText = output.innerText.trim();
  }

  // Copy vào clipboard
  const tempElement = document.createElement("textarea");
  tempElement.value = cleanText;
  document.body.appendChild(tempElement);
  tempElement.select();
  try {
    document.execCommand("copy");
    alert("✅ Đã sao chép kết quả (không có dấu cách thừa)!");
  } catch (err) {
    alert("❌ Không thể sao chép.");
  }
  document.body.removeChild(tempElement);
}


</script>

</body>
</html>
