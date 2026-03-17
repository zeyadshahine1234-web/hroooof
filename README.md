<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>حروف مع أحمد</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background: #ececec;
      font-family: "Tahoma", "Arial", sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 24px;
      color: #222;
    }

    .page {
      width: min(1450px, 96vw);
    }

    /* اللوجو */
    .site-header {
      display: flex;
      justify-content: flex-start;
      margin-bottom: 14px;
      padding-right: 8px;
    }

    .logo {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      font-size: 30px;
      font-weight: 800;
      color: #2b2b2b;
      letter-spacing: 0.3px;
      line-height: 1;
    }

    .logo-badge {
      width: 16px;
      height: 16px;
      background: linear-gradient(135deg, #0a9900 50%, #f6a300 50%);
      border-radius: 4px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.12);
      flex-shrink: 0;
    }

    .logo span {
      display: inline-block;
      padding-top: 2px;
    }

    /* الإطار الخارجي */
    .frame {
      position: relative;
      border-radius: 34px;
      padding: 26px;
      background: #ffffff;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.12);
      overflow: hidden;
    }

    /* الأعلى والأسفل أخضر */
    .frame::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 34px;
      background:
        linear-gradient(
          to bottom,
          #089000 0 22px,
          transparent 22px calc(100% - 22px),
          #089000 calc(100% - 22px) 100%
        );
      pointer-events: none;
      z-index: 0;
    }

    /* اليمين واليسار برتقالي */
    .frame::after {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 34px;
      background:
        linear-gradient(
          to right,
          #f7a600 0 48px,
          transparent 48px calc(100% - 48px),
          #f7a600 calc(100% - 48px) 100%
        );
      pointer-events: none;
      z-index: 0;
    }

    .container {
      position: relative;
      z-index: 1;
      background: #f8f8f8;
      border-radius: 28px;
      min-height: 720px;
      padding: 40px 24px;
      box-shadow:
        inset 0 1px 0 rgba(255,255,255,0.9),
        0 10px 24px rgba(0,0,0,0.06);
    }

    /* منطقة الشبكة */
    .board-wrap {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 620px;
    }

    .board {
      display: flex;
      flex-direction: column;
      align-items: center;
      direction: ltr;
    }

    .row {
      display: flex;
      justify-content: center;
      margin-top: -16px; /* يلزق الصفوف ببعض */
    }

    .row:first-child {
      margin-top: 0;
    }

    .row.offset {
      transform: translateX(48px);
    }

    .hex {
      position: relative;
      width: 92px;
      height: 104px;
      margin-left: -6px; /* يلزق السداسيات ببعض أفقياً */
      clip-path: polygon(
        50% 0%,
        100% 25%,
        100% 75%,
        50% 100%,
        0% 75%,
        0% 25%
      );
      background: #ffffff;
      border: none;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 24px;
      font-weight: 800;
      color: #7c178a;
      cursor: pointer;
      user-select: none;
      transition: transform 0.18s ease, filter 0.18s ease;
      box-shadow:
        inset 0 0 0 2.5px #d4d4d4,
        0 4px 10px rgba(0,0,0,0.05);
      z-index: 1;
    }

    .hex:first-child {
      margin-left: 0;
    }

    .hex:hover {
      transform: translateY(-2px);
      filter: brightness(0.98);
      z-index: 3;
    }

    /* طبقة إضافية لإبراز الحواف */
    .hex::before {
      content: "";
      position: absolute;
      inset: 0;
      clip-path: inherit;
      box-shadow: inset 0 0 0 1px rgba(255,255,255,0.7);
      pointer-events: none;
    }

    .hex.white {
      background: #fcfcfc;
      color: #8a1597;
      box-shadow:
        inset 0 0 0 2.5px #d0d0d0,
        0 3px 8px rgba(0,0,0,0.04);
    }

    .hex.yellow {
      background: #f2c230;
      color: #222;
      box-shadow:
        inset 0 0 0 2.5px #dcac12,
        0 5px 12px rgba(0,0,0,0.08);
    }

    .hex.green {
      background: #3da768;
      color: #fff;
      box-shadow:
        inset 0 0 0 2.5px #338b56,
        0 6px 14px rgba(0,0,0,0.10);
    }

    .hex.orange {
      background: #f4a30a;
      color: #fff;
      box-shadow:
        inset 0 0 0 2.5px #d58900,
        0 6px 14px rgba(0,0,0,0.10);
    }

    @media (max-width: 1100px) {
      .logo {
        font-size: 25px;
      }

      .container {
        min-height: auto;
      }

      .hex {
        width: 76px;
        height: 86px;
        font-size: 21px;
      }

      .row.offset {
        transform: translateX(39px);
      }
    }

    @media (max-width: 760px) {
      body {
        padding: 12px;
      }

      .frame {
        padding: 16px;
        border-radius: 24px;
      }

      .container {
        padding: 24px 10px;
        border-radius: 20px;
      }

      .logo {
        font-size: 20px;
      }

      .hex {
        width: 58px;
        height: 66px;
        font-size: 17px;
        margin-left: -4px;
      }

      .row {
        margin-top: -10px;
      }

      .row.offset {
        transform: translateX(30px);
      }
    }
  </style>
</head>
<body>

  <div class="page">
    <div class="site-header">
      <div class="logo">
        <div class="logo-badge"></div>
        <span>حروف مع أحمد</span>
      </div>
    </div>

    <div class="frame">
      <div class="container">
        <div class="board-wrap">
          <div class="board" id="board"></div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const letters = [
      "م","ا","ق","س","هـ",
      "ة","ط","ع","و","ل",
      "ف","ن","ص","د","ي",
      "ر","ب","ت","ث","ج",
      "ح","خ","ذ","ز","ش"
    ];

    function shuffle(array) {
      const arr = [...array];
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
      return arr;
    }

    const shuffled = shuffle(letters);

    const rows = [
      shuffled.slice(0, 5),
      shuffled.slice(5, 10),
      shuffled.slice(10, 15),
      shuffled.slice(15, 20),
      shuffled.slice(20, 25)
    ];

    const board = document.getElementById("board");

    rows.forEach((rowLetters, rowIndex) => {
      const row = document.createElement("div");
      row.className = rowIndex % 2 === 1 ? "row offset" : "row";

      rowLetters.forEach(letter => {
        const hex = document.createElement("div");
        hex.className = "hex white";
        hex.textContent = letter;

        const colors = ["white", "yellow", "green", "orange"];
        let index = 0;

        hex.addEventListener("click", () => {
          hex.classList.remove(colors[index]);
          index = (index + 1) % colors.length;
          hex.classList.add(colors[index]);
        });

        row.appendChild(hex);
      });

      board.appendChild(row);
    });
  </script>

</body>
</html>
