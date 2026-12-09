<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>テナント週間シート＆日・週・月比較</title>
<style>
  :root {
    --primary: #1a73e8;
    --primary-light: #e8f0fe;
    --bg: #f4f6f9;
    --card: #ffffff;
    --text: #202124;
    --muted: #5f6368;
    --border: #dadce0;
    --unfilled: #fff8e1;
    --active-ring: #ff9800;
  }
  * {
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
    user-select: none;
  }
  body {
    margin: 0;
    padding: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Yu Gothic", sans-serif;
    background: var(--bg);
    color: var(--text);
    display: flex;
    flex-direction: column;
    height: 100dvh;
    overflow: hidden;
  }

  /* 上部ヘッダー */
  header {
    background: var(--card);
    border-bottom: 1px solid var(--border);
    padding: 8px 10px 0;
    flex-shrink: 0;
    z-index: 10;
  }
  .week-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 6px;
    margin-bottom: 6px;
  }
  .nav-btn {
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 5px 10px;
    font-size: 13px;
    font-weight: bold;
    color: var(--text);
    white-space: nowrap;
  }
  .week-title {
    font-size: 14px;
    font-weight: 800;
    color: var(--primary);
    text-align: center;
    flex: 1;
  }
  .menu-btn {
    background: var(--primary-light);
    color: var(--primary);
    border: none;
    border-radius: 6px;
    padding: 5px 10px;
    font-size: 12px;
    font-weight: bold;
    white-space: nowrap;
  }

  /* 集計サマリー */
  .summary-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 6px;
    margin-bottom: 8px;
  }
  .sum-card {
    background: var(--bg);
    border-radius: 6px;
    padding: 4px 6px;
    text-align: center;
  }
  .sum-card.highlight {
    background: var(--primary-light);
    border: 1px solid #c2dbff;
  }
  .sum-title {
    font-size: 10px;
    color: var(--muted);
    font-weight: bold;
  }
  .sum-sales {
    font-size: 12.5px;
    font-weight: 800;
    color: var(--text);
    margin: 1px 0;
    white-space: nowrap;
  }
  .sum-cust {
    font-size: 10.5px;
    color: var(--muted);
  }

  /* 表示切替タブ（入力 / 日別 / 週間 / 月間） */
  .view-tabs {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 4px;
  }
  .tab-btn {
    background: transparent;
    border: none;
    border-bottom: 3px solid transparent;
    padding: 7px 4px;
    font-size: 12.5px;
    font-weight: bold;
    color: var(--muted);
    text-align: center;
  }
  .tab-btn.active {
    color: var(--primary);
    border-bottom-color: var(--primary);
  }

  /* メイン領域 */
  main {
    flex: 1;
    overflow: auto;
    padding: 6px 8px;
  }

  /* === 1. 入力シートスタイル === */
  .sheet-table {
    border-collapse: separate;
    border-spacing: 0 5px;
    width: max-content;
    min-width: 100%;
  }
  .sheet-table th {
    position: sticky;
    top: 0;
    background: var(--bg);
    z-index: 4;
    font-size: 11px;
    color: var(--muted);
    padding: 4px 6px;
    text-align: center;
    font-weight: bold;
  }
  .sheet-table th.sticky-col {
    left: 0;
    z-index: 6;
    text-align: left;
    background: var(--bg);
    min-width: 105px;
    max-width: 120px;
  }
  .tenant-row td {
    background: var(--card);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    padding: 5px 4px;
    vertical-align: middle;
  }
  .tenant-row.unfilled td {
    background: var(--unfilled);
  }
  .tenant-row td:first-child {
    border-left: 1px solid var(--border);
    border-top-left-radius: 8px;
    border-bottom-left-radius: 8px;
    position: sticky;
    left: 0;
    z-index: 3;
    min-width: 105px;
    max-width: 120px;
    padding-left: 8px;
    padding-right: 6px;
    box-shadow: 2px 0 4px rgba(0,0,0,0.04);
  }
  .tenant-row.unfilled td:first-child {
    background: #fff3cd;
  }
  .tenant-row td:last-child {
    border-right: 1px solid var(--border);
    border-top-right-radius: 8px;
    border-bottom-right-radius: 8px;
  }
  .tenant-name-box {
    font-size: 12.5px;
    font-weight: bold;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .tenant-sub {
    font-size: 10px;
    color: var(--muted);
    font-weight: normal;
  }

  .day-pair {
    display: flex;
    gap: 3px;
    align-items: center;
  }
  .cell-box {
    background: #f8f9fa;
    border: 1.5px solid var(--border);
    border-radius: 5px;
    height: 34px;
    padding: 0 5px;
    font-size: 13px;
    font-weight: bold;
    font-variant-numeric: tabular-nums;
    display: flex;
    align-items: center;
    justify-content: flex-end;
    white-space: nowrap;
  }
  .cell-box.cust { width: 44px; }
  .cell-box.sales { width: 78px; }
  .cell-box.empty {
    color: #b0b5ba;
    font-weight: normal;
    font-size: 11px;
    justify-content: center;
  }
  .cell-box.active {
    background: #ffffff;
    border-color: var(--active-ring);
    box-shadow: 0 0 0 2px rgba(255, 152, 0, 0.3);
    color: var(--text);
  }

  /* === 2. 比較一覧ビュー（日別・週間・月間） === */
  .comp-toolbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 6px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 6px 8px;
    margin-bottom: 6px;
  }
  .comp-period-nav {
    display: flex;
    align-items: center;
    gap: 6px;
    font-size: 13px;
    font-weight: bold;
  }
  .mini-nav {
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 5px;
    padding: 4px 8px;
    font-size: 12px;
    font-weight: bold;
  }
  .sort-select {
    border: 1px solid var(--border);
    border-radius: 5px;
    padding: 4px 6px;
    font-size: 12px;
    font-weight: bold;
    background: var(--bg);
    color: var(--text);
  }

  .comp-table {
    width: 100%;
    border-collapse: collapse;
    background: var(--card);
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 1px 2px rgba(0,0,0,0.05);
  }
  .comp-table th {
    background: #eef2f7;
    font-size: 11px;
    color: var(--muted);
    padding: 7px 6px;
    text-align: right;
    border-bottom: 1px solid var(--border);
    white-space: nowrap;
  }
  .comp-table th:first-child {
    text-align: left;
    padding-left: 10px;
  }
  .comp-table td {
    padding: 7px 6px;
    border-bottom: 1px solid #f0f0f0;
    font-size: 12.5px;
    text-align: right;
    font-variant-numeric: tabular-nums;
    vertical-align: middle;
  }
  .comp-table td:first-child {
    text-align: left;
    padding-left: 10px;
    font-weight: bold;
    max-width: 115px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .comp-table tr.total-row td {
    background: var(--primary-light);
    font-weight: 800;
    border-top: 1.5px solid #b6d4fe;
    border-bottom: none;
  }
  .rank-badge {
    display: inline-block;
    width: 16px;
    height: 16px;
    line-height: 16px;
    text-align: center;
    border-radius: 4px;
    font-size: 10px;
    background: #e8eaed;
    color: #5f6368;
    margin-right: 4px;
  }
  .rank-badge.top1 { background: #fdd663; color: #3c2a00; }
  .rank-badge.top2 { background: #dadce0; color: #202124; }
  .rank-badge.top3 { background: #f6aea9; color: #3c0a06; }

  .share-bar-wrap {
    width: 100%;
    height: 5px;
    background: #edf0f5;
    border-radius: 3px;
    margin-top: 3px;
    overflow: hidden;
  }
  .share-bar-fill {
    height: 100%;
    background: var(--primary);
    border-radius: 3px;
  }
  .sub-metric {
    font-size: 10px;
    color: var(--muted);
    display: block;
  }

  /* 週間比較時の日別展開行 */
  .detail-subrow td {
    background: #fafbfc;
    padding: 6px 8px;
    text-align: left !important;
  }
  .mini-days-grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 3px;
    text-align: center;
  }
  .mini-day-card {
    background: #fff;
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 3px 2px;
    font-size: 10px;
  }
  .mini-day-card strong {
    display: block;
    font-size: 10.5px;
    color: var(--text);
  }

  /* 下部：専用大型テンキー */
  .keypad-container {
    background: #e2e6ec;
    padding: 6px;
    border-top: 1px solid var(--border);
    flex-shrink: 0;
  }
  .keypad-container.hidden {
    display: none;
  }
  .keypad-status {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 6px;
    padding: 2px 4px 5px;
    font-size: 12px;
    font-weight: bold;
    color: #202124;
  }
  .status-text {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    flex: 1;
  }
  .unit-toggle {
    background: #ffffff;
    border: 1px solid #bbb;
    border-radius: 5px;
    padding: 3px 8px;
    font-size: 11px;
    font-weight: bold;
    flex-shrink: 0;
  }
  .unit-toggle.on {
    background: #2e7d32;
    color: #ffffff;
    border-color: #2e7d32;
  }
  .keypad-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 5px;
  }
  .key {
    background: #ffffff;
    border: none;
    border-radius: 6px;
    height: 43px;
    font-size: 19px;
    font-weight: bold;
    color: var(--text);
    box-shadow: 0 1px 2px rgba(0,0,0,0.15);
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .key:active {
    background: #d0d7de;
    transform: translateY(1px);
  }
  .key.fn {
    background: #cfd6e0;
    font-size: 14px;
  }
  .key.next {
    background: var(--primary);
    color: #ffffff;
    font-size: 15px;
    grid-row: span 2;
    height: auto;
  }
  .key.next:active {
    background: #1557b0;
  }

  /* モーダル */
  .modal-backdrop {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.5);
    z-index: 100;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }
  .modal-backdrop.open {
    display: flex;
  }
  .modal {
    background: #ffffff;
    border-radius: 12px;
    width: 100%;
    max-width: 440px;
    max-height: 85dvh;
    display: flex;
    flex-direction: column;
    overflow: hidden;
  }
  .modal-header {
    padding: 12px 16px;
    border-bottom: 1px solid var(--border);
    font-weight: bold;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .modal-body {
    padding: 12px 16px;
    overflow-y: auto;
    font-size: 14px;
  }
  .btn {
    padding: 7px 12px;
    border-radius: 6px;
    border: 1px solid var(--border);
    background: #ffffff;
    font-weight: bold;
    font-size: 12px;
  }
  .btn.primary {
    background: var(--primary);
    color: #ffffff;
    border: none;
  }
  .tenant-edit-row {
    display: flex;
    align-items: center;
    gap: 8px;
    margin-bottom: 7px;
  }
  .tenant-edit-row input {
    flex: 1;
    padding: 7px 8px;
    border: 1px solid var(--border);
    border-radius: 6px;
    font-size: 14px;
    user-select: text;
  }
</style>
</head>
<body>

<header>
  <div class="week-bar">
    <button class="nav-btn" onclick="shiftPeriod(-1)">◀ 前へ</button>
    <div class="week-title" id="topHeaderLabel">週間 (月〜日)</div>
    <button class="nav-btn" onclick="shiftPeriod(1)">次へ ▶</button>
    <button class="menu-btn" onclick="openModal()">出力・設定</button>
  </div>

  <div class="summary-grid">
    <div class="sum-card" id="cardDay">
      <div class="sum-title" id="daySumTitle">当日合計</div>
      <div class="sum-sales" id="daySales">¥0</div>
      <div class="sum-cust" id="dayCust">0人</div>
    </div>
    <div class="sum-card highlight" id="cardWeek">
      <div class="sum-title">週間合計(月〜日)</div>
      <div class="sum-sales" id="weekSales">¥0</div>
      <div class="sum-cust" id="weekCust">0人</div>
    </div>
    <div class="sum-card" id="cardMonth">
      <div class="sum-title" id="monthSumTitle">月間合計</div>
      <div class="sum-sales" id="monthSales">¥0</div>
      <div class="sum-cust" id="monthCust">0人</div>
    </div>
  </div>

  <div class="view-tabs">
    <button class="tab-btn active" id="tab-input" onclick="switchView('input')">入力(週)</button>
    <button class="tab-btn" id="tab-daily" onclick="switchView('daily')">日別比較</button>
    <button class="tab-btn" id="tab-weekly" onclick="switchView('weekly')">週間比較</button>
    <button class="tab-btn" id="tab-monthly" onclick="switchView('monthly')">月間比較</button>
  </div>
</header>

<main id="mainArea"></main>

<div class="keypad-container" id="keypadContainer">
  <div class="keypad-status">
    <span class="status-text" id="activeStatusLabel">テナント1｜月曜 客数</span>
    <button class="unit-toggle" id="thousandBtn" onclick="toggleThousandMode()">千円:OFF</button>
  </div>
  <div class="keypad-grid">
    <button class="key" onclick="pressKey('7')">7</button>
    <button class="key" onclick="pressKey('8')">8</button>
    <button class="key" onclick="pressKey('9')">9</button>
    <button class="key fn" onclick="pressBackspace()">⌫</button>

    <button class="key" onclick="pressKey('4')">4</button>
    <button class="key" onclick="pressKey('5')">5</button>
    <button class="key" onclick="pressKey('6')">6</button>
    <button class="key fn" onclick="pressClear()">クリア</button>

    <button class="key" onclick="pressKey('1')">1</button>
    <button class="key" onclick="pressKey('2')">2</button>
    <button class="key" onclick="pressKey('3')">3</button>
    <button class="key next" onclick="pressNext()">次へ ⏎</button>

    <button class="key" onclick="pressKey('0')">0</button>
    <button class="key" onclick="pressKey('00')">00</button>
    <button class="key" onclick="pressKey('000')">000</button>
  </div>
</div>

<!-- 出力・店舗名設定モーダル -->
<div class="modal-backdrop" id="modalBackdrop">
  <div class="modal">
    <div class="modal-header">
      <span>データ出力・店舗名設定</span>
      <button class="btn" onclick="closeModal()">閉じる</button>
    </div>
    <div class="modal-body">
      <div style="margin-bottom:16px;">
        <strong>📊 データ出力・コピー</strong>
        <p style="font-size:12px; color:#555; margin:4px 0 8px;">表示中の週（月〜日）をExcel/スプレッドシート貼付用にコピー、または全データCSVを保存します。</p>
        <div style="display:flex; gap:8px;">
          <button class="btn primary" style="flex:1;" onclick="copyWeekTSV()">この週をコピー</button>
          <button class="btn" style="flex:1;" onclick="downloadCSV()">全データCSV出力</button>
        </div>
      </div>

      <div>
        <strong>🏪 テナント名称の変更（11店舗）</strong>
        <p style="font-size:12px; color:#555; margin:4px 0 8px;">施設資料の縦列と同じ順番で店舗名を設定できます。</p>
        <div id="tenantNameEditList"></div>
      </div>
    </div>
  </div>
</div>

<script>
  const STORAGE_KEY_DATA = 'tenant_weekly_sheet_v2';
  const STORAGE_KEY_NAMES = 'tenant_weekly_names_v2';
  const TENANT_COUNT = 11;
  const DAY_LABELS = ['月', '火', '水', '木', '金', '土', '日'];

  let tenantNames = JSON.parse(localStorage.getItem(STORAGE_KEY_NAMES)) ||
    Array.from({ length: TENANT_COUNT }, (_, i) => `テナント${i + 1}`);

  let allData = JSON.parse(localStorage.getItem(STORAGE_KEY_DATA)) || {};

  let currentView = 'input';
  let currentMondayStr = getMondayStr(new Date());
  let activeTenantIdx = 0;
  let activeDayIdx = 0;
  let activeField = 'cust';
  let isNewInput = true;
  let thousandMode = false;

  let sortMode = 'default';
  let expandedTenantIdx = null;
  let selectedMonthStr = formatDate(new Date()).slice(0, 7);

  function formatDate(d) {
    const y = d.getFullYear();
    const m = String(d.getMonth() + 1).padStart(2, '0');
    const day = String(d.getDate()).padStart(2, '0');
    return `${y}-${m}-${day}`;
  }

  function parseDate(str) {
    const [y, m, d] = str.split('-').map(Number);
    return new Date(y, m - 1, d);
  }

  function getMondayStr(dateObj) {
    const d = new Date(dateObj.getFullYear(), dateObj.getMonth(), dateObj.getDate());
    const day = d.getDay();
    const diff = day === 0 ? -6 : 1 - day;
    d.setDate(d.getDate() + diff);
    return formatDate(d);
  }

  function getWeekDateStrings(mondayStr) {
    const mon = parseDate(mondayStr);
    const list = [];
    for (let i = 0; i < 7; i++) {
      const temp = new Date(mon);
      temp.setDate(mon.getDate() + i);
      list.push(formatDate(temp));
    }
    return list;
  }

  function ensureDayRecord(dateStr, tenantIdx) {
    if (!allData[dateStr]) {
      allData[dateStr] = Array.from({ length: TENANT_COUNT }, () => ({ cust: null, sales: null }));
    }
    if (!allData[dateStr][tenantIdx]) {
      allData[dateStr][tenantIdx] = { cust: null, sales: null };
    }
    return allData[dateStr][tenantIdx];
  }

  function saveData() {
    localStorage.setItem(STORAGE_KEY_DATA, JSON.stringify(allData));
  }

  function saveNames() {
    localStorage.setItem(STORAGE_KEY_NAMES, JSON.stringify(tenantNames));
  }

  function switchView(view) {
    finalizeThousandIfNeeded();
    currentView = view;
    expandedTenantIdx = null;

    if (view === 'monthly') {
      const weekDates = getWeekDateStrings(currentMondayStr);
      selectedMonthStr = weekDates[activeDayIdx].slice(0, 7);
    }
    render();
  }

  function shiftPeriod(dir) {
    finalizeThousandIfNeeded();
    if (currentView === 'daily') {
      const weekDates = getWeekDateStrings(currentMondayStr);
      const cur = parseDate(weekDates[activeDayIdx]);
      cur.setDate(cur.getDate() + dir);
      currentMondayStr = getMondayStr(cur);
      const dow = cur.getDay();
      activeDayIdx = dow === 0 ? 6 : dow - 1;
    } else if (currentView === 'monthly') {
      const [y, m] = selectedMonthStr.split('-').map(Number);
      const d = new Date(y, m - 1 + dir, 1);
      selectedMonthStr = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`;
    } else {
      const mon = parseDate(currentMondayStr);
      mon.setDate(mon.getDate() + dir * 7);
      currentMondayStr = formatDate(mon);
      activeTenantIdx = 0;
      activeDayIdx = 0;
      activeField = 'cust';
      isNewInput = true;
    }
    render();
  }

  function selectCell(tIdx, dIdx, field) {
    finalizeThousandIfNeeded();
    activeTenantIdx = tIdx;
    activeDayIdx = dIdx;
    activeField = field;
    isNewInput = true;
    render();
  }

  function pressKey(digitStr) {
    const weekDates = getWeekDateStrings(currentMondayStr);
    const rec = ensureDayRecord(weekDates[activeDayIdx], activeTenantIdx);
    const maxLen = activeField === 'cust' ? 3 : 7;

    let currentVal = rec[activeField];
    if (isNewInput || currentVal === null) {
      const num = Number(digitStr);
      if (String(num).length > maxLen) return;
      currentVal = num;
      isNewInput = false;
    } else {
      const nextStr = String(currentVal) + digitStr;
      if (nextStr.length > maxLen) return;
      currentVal = Number(nextStr);
    }

    rec[activeField] = currentVal;
    saveData();
    render();
  }

  function pressBackspace() {
    const weekDates = getWeekDateStrings(currentMondayStr);
    const rec = ensureDayRecord(weekDates[activeDayIdx], activeTenantIdx);
    const val = rec[activeField];
    if (val === null) return;

    const s = String(val);
    if (s.length <= 1 || isNewInput) {
      rec[activeField] = null;
    } else {
      rec[activeField] = Number(s.slice(0, -1));
    }
    isNewInput = false;
    saveData();
    render();
  }

  function pressClear() {
    const weekDates = getWeekDateStrings(currentMondayStr);
    const rec = ensureDayRecord(weekDates[activeDayIdx], activeTenantIdx);
    rec[activeField] = null;
    isNewInput = true;
    saveData();
    render();
  }

  function finalizeThousandIfNeeded() {
    if (thousandMode && activeField === 'sales' && !isNewInput) {
      const weekDates = getWeekDateStrings(currentMondayStr);
      const rec = ensureDayRecord(weekDates[activeDayIdx], activeTenantIdx);
      if (rec.sales !== null && rec.sales > 0) {
        const converted = rec.sales * 1000;
        if (converted <= 9999999) {
          rec.sales = converted;
          saveData();
        }
      }
    }
  }

  function pressNext() {
    finalizeThousandIfNeeded();

    if (activeField === 'cust') {
      activeField = 'sales';
    } else {
      activeField = 'cust';
      if (activeDayIdx < 6) {
        activeDayIdx++;
      } else {
        activeDayIdx = 0;
        activeTenantIdx = (activeTenantIdx + 1) % TENANT_COUNT;
      }
    }
    isNewInput = true;
    render();
    scrollToActiveCell();
  }

  function scrollToActiveCell() {
    const cell = document.getElementById(`cell-${activeTenantIdx}-${activeDayIdx}-${activeField}`);
    if (cell) {
      cell.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' });
    }
  }

  function toggleThousandMode() {
    finalizeThousandIfNeeded();
    thousandMode = !thousandMode;
    isNewInput = true;
    const btn = document.getElementById('thousandBtn');
    btn.textContent = thousandMode ? '千円:ON' : '千円:OFF';
    btn.classList.toggle('on', thousandMode);
  }

  function changeSort(val) {
    sortMode = val;
    render();
  }

  function toggleExpandTenant(tIdx) {
    expandedTenantIdx = (expandedTenantIdx === tIdx) ? null : tIdx;
    render();
  }

  function render() {
    const weekDates = getWeekDateStrings(currentMondayStr);
    const focusDateStr = weekDates[activeDayIdx];

    ['input', 'daily', 'weekly', 'monthly'].forEach(v => {
      document.getElementById(`tab-${v}`).classList.toggle('active', currentView === v);
    });

    document.getElementById('keypadContainer').classList.toggle('hidden', currentView !== 'input');

    const monShort = weekDates[0].slice(5).replace('-', '/');
    const sunShort = weekDates[6].slice(5).replace('-', '/');
    if (currentView === 'daily') {
      const md = focusDateStr.slice(5).replace('-', '/');
      document.getElementById('topHeaderLabel').textContent = `${md} (${DAY_LABELS[activeDayIdx]}) 日別比較`;
    } else if (currentView === 'monthly') {
      const [y, m] = selectedMonthStr.split('-');
      document.getElementById('topHeaderLabel').textContent = `${y}年${Number(m)}月 月間比較`;
    } else {
      document.getElementById('topHeaderLabel').textContent = `${monShort}(月) 〜 ${sunShort}(日)`;
    }

    updateSummaries(weekDates, focusDateStr);

    if (currentView === 'input') {
      renderInputSheet(weekDates);
    } else {
      renderComparisonView(weekDates, focusDateStr);
    }
  }

  function updateSummaries(weekDates, focusDateStr) {
    let dCust = 0, dSales = 0;
    if (allData[focusDateStr]) {
      allData[focusDateStr].forEach(r => {
        if (r) { dCust += (r.cust || 0); dSales += (r.sales || 0); }
      });
    }
    const md = focusDateStr.slice(5).replace('-', '/');
    document.getElementById('daySumTitle').textContent = `${md}(${DAY_LABELS[activeDayIdx]})合計`;
    document.getElementById('daySales').textContent = `¥${dSales.toLocaleString()}`;
    document.getElementById('dayCust').textContent = `${dCust.toLocaleString()}人`;

    let wCust = 0, wSales = 0;
    weekDates.forEach(dt => {
      if (allData[dt]) {
        allData[dt].forEach(r => {
          if (r) { wCust += (r.cust || 0); wSales += (r.sales || 0); }
        });
      }
    });
    document.getElementById('weekSales').textContent = `¥${wSales.toLocaleString()}`;
    document.getElementById('weekCust').textContent = `${wCust.toLocaleString()}人`;

    const targetMonth = (currentView === 'monthly') ? selectedMonthStr : focusDateStr.slice(0, 7);
    let mCust = 0, mSales = 0;
    Object.keys(allData).forEach(dt => {
      if (dt.startsWith(targetMonth)) {
        allData[dt].forEach(r => {
          if (r) { mCust += (r.cust || 0); mSales += (r.sales || 0); }
        });
      }
    });
    const mNum = Number(targetMonth.slice(5, 7));
    document.getElementById('monthSumTitle').textContent = `${mNum}月度合計`;
    document.getElementById('monthSales').textContent = `¥${mSales.toLocaleString()}`;
    document.getElementById('monthCust').textContent = `${mCust.toLocaleString()}人`;

    document.getElementById('cardDay').classList.toggle('highlight', currentView === 'daily');
    document.getElementById('cardWeek').classList.toggle('highlight', currentView === 'input' || currentView === 'weekly');
    document.getElementById('cardMonth').classList.toggle('highlight', currentView === 'monthly');
  }

  function renderInputSheet(weekDates) {
    const mainEl = document.getElementById('mainArea');

    let headHtml = `<th class="sticky-col">テナント</th>`;
    weekDates.forEach((dt, idx) => {
      const md = dt.slice(5).replace('-', '/');
      headHtml += `<th>${DAY_LABELS[idx]} (${md})<br><span style="font-size:9.5px;font-weight:normal;">客数 / 売上</span></th>`;
    });

    let bodyHtml = '';
    for (let t = 0; t < TENANT_COUNT; t++) {
      let hasAnyUnfilled = false;
      let tWeekCust = 0;
      let tWeekSales = 0;
      let cellsHtml = '';

      for (let d = 0; d < 7; d++) {
        const rec = ensureDayRecord(weekDates[d], t);
        if (rec.cust === null || rec.sales === null) hasAnyUnfilled = true;
        tWeekCust += (rec.cust || 0);
        tWeekSales += (rec.sales || 0);

        const cActive = (activeTenantIdx === t && activeDayIdx === d && activeField === 'cust') ? 'active' : '';
        const sActive = (activeTenantIdx === t && activeDayIdx === d && activeField === 'sales') ? 'active' : '';
        const cClass = rec.cust === null ? 'empty' : '';
        const sClass = rec.sales === null ? 'empty' : '';
        const cText = rec.cust === null ? '-' : rec.cust.toLocaleString();
        const sText = rec.sales === null ? '-' : rec.sales.toLocaleString();

        cellsHtml += `
          <td>
            <div class="day-pair">
              <div id="cell-${t}-${d}-cust" class="cell-box cust ${cClass} ${cActive}"
                   onclick="selectCell(${t}, ${d}, 'cust')">${cText}</div>
              <div id="cell-${t}-${d}-sales" class="cell-box sales ${sClass} ${sActive}"
                   onclick="selectCell(${t}, ${d}, 'sales')">${sText}</div>
            </div>
          </td>
        `;
      }

      bodyHtml += `
        <tr class="tenant-row ${hasAnyUnfilled ? 'unfilled' : ''}">
          <td>
            <div class="tenant-name-box">${t + 1}. ${escapeHtml(tenantNames[t])}</div>
            <div class="tenant-sub">週計: ¥${tWeekSales.toLocaleString()} / ${tWeekCust.toLocaleString()}人</div>
          </td>
          ${cellsHtml}
        </tr>
      `;
    }

    mainEl.innerHTML = `
      <table class="sheet-table">
        <thead><tr>${headHtml}</tr></thead>
        <tbody>${bodyHtml}</tbody>
      </table>
    `;

    const fLabel = activeField === 'cust' ? '客数' : '売上';
    document.getElementById('activeStatusLabel').textContent =
      `${tenantNames[activeTenantIdx]}｜${DAY_LABELS[activeDayIdx]}曜 ${fLabel}`;
  }

  function renderComparisonView(weekDates, focusDateStr) {
    const mainEl = document.getElementById('mainArea');

    const rows = [];
    for (let t = 0; t < TENANT_COUNT; t++) {
      let cust = 0, sales = 0;
      if (currentView === 'daily') {
        const r = allData[focusDateStr] && allData[focusDateStr][t];
        if (r) { cust = r.cust || 0; sales = r.sales || 0; }
      } else if (currentView === 'weekly') {
        weekDates.forEach(dt => {
          const r = allData[dt] && allData[dt][t];
          if (r) { cust += (r.cust || 0); sales += (r.sales || 0); }
        });
      } else if (currentView === 'monthly') {
        Object.keys(allData).forEach(dt => {
          if (dt.startsWith(selectedMonthStr)) {
            const r = allData[dt][t];
            if (r) { cust += (r.cust || 0); sales += (r.sales || 0); }
          }
        });
      }
      const avg = cust > 0 ? Math.round(sales / cust) : 0;
      rows.push({ idx: t, name: tenantNames[t], cust, sales, avg });
    }

    const totalCust = rows.reduce((s, r) => s + r.cust, 0);
    const totalSales = rows.reduce((s, r) => s + r.sales, 0);
    const totalAvg = totalCust > 0 ? Math.round(totalSales / totalCust) : 0;
    const maxSales = Math.max(...rows.map(r => r.sales), 1);

    const bySalesDesc = [...rows].sort((a, b) => b.sales - a.sales);
    const rankMap = {};
    bySalesDesc.forEach((r, i) => { rankMap[r.idx] = r.sales > 0 ? i + 1 : '-'; });

    let displayRows = [...rows];
    if (sortMode === 'sales') displayRows.sort((a, b) => b.sales - a.sales);
    else if (sortMode === 'cust') displayRows.sort((a, b) => b.cust - a.cust);
    else if (sortMode === 'avg') displayRows.sort((a, b) => b.avg - a.avg);

    let periodLabel = '';
    if (currentView === 'daily') {
      periodLabel = `${focusDateStr.slice(5).replace('-', '/')} (${DAY_LABELS[activeDayIdx]})`;
    } else if (currentView === 'weekly') {
      periodLabel = `${weekDates[0].slice(5).replace('-', '/')}〜${weekDates[6].slice(5).replace('-', '/')}`;
    } else {
      const [y, m] = selectedMonthStr.split('-');
      periodLabel = `${y}年${Number(m)}月度`;
    }

    let tableRowsHtml = displayRows.map(r => {
      const rank = rankMap[r.idx];
      const rankClass = rank === 1 ? 'top1' : (rank === 2 ? 'top2' : (rank === 3 ? 'top3' : ''));
      const sharePct = totalSales > 0 ? ((r.sales / totalSales) * 100).toFixed(1) : '0.0';
      const barWidth = totalSales > 0 ? Math.round((r.sales / maxSales) * 100) : 0;
      const clickable = currentView === 'weekly' ? `onclick="toggleExpandTenant(${r.idx})" style="cursor:pointer;"` : '';

      let html = `
        <tr ${clickable}>
          <td>
            <span class="rank-badge ${rankClass}">${rank}</span>${escapeHtml(r.name)}
            <div class="share-bar-wrap"><div class="share-bar-fill" style="width:${barWidth}%;"></div></div>
          </td>
          <td><strong>${r.cust.toLocaleString()}</strong><span class="sub-metric">人</span></td>
          <td><strong>¥${r.sales.toLocaleString()}</strong><span class="sub-metric">構成比 ${sharePct}%</span></td>
          <td>¥${r.avg.toLocaleString()}</td>
        </tr>
      `;

      if (currentView === 'weekly' && expandedTenantIdx === r.idx) {
        const miniCards = weekDates.map((dt, dIdx) => {
          const rec = (allData[dt] && allData[dt][r.idx]) || { cust: 0, sales: 0 };
          const s = rec.sales || 0;
          const c = rec.cust || 0;
          return `
            <div class="mini-day-card">
              <div>${DAY_LABELS[dIdx]}</div>
              <strong>${s >= 10000 ? (s / 10000).toFixed(1) + '万' : s.toLocaleString()}</strong>
              <span style="color:#666;">${c}人</span>
            </div>
          `;
        }).join('');
        html += `
          <tr class="detail-subrow">
            <td colspan="4"><div class="mini-days-grid">${miniCards}</div></td>
          </tr>
        `;
      }
      return html;
    }).join('');

    const hintHtml = currentView === 'weekly'
      ? `<div style="font-size:11px; color:#5f6368; margin-bottom:4px;">※店舗行をタップすると月〜日の日別内訳を開きます</div>`
      : '';

    mainEl.innerHTML = `
      <div class="comp-toolbar">
        <div class="comp-period-nav">
          <button class="mini-nav" onclick="shiftPeriod(-1)">◀</button>
          <span>${periodLabel}</span>
          <button class="mini-nav" onclick="shiftPeriod(1)">▶</button>
        </div>
        <select class="sort-select" onchange="changeSort(this.value)">
          <option value="default" ${sortMode === 'default' ? 'selected' : ''}>店舗順</option>
          <option value="sales" ${sortMode === 'sales' ? 'selected' : ''}>売上高い順</option>
          <option value="cust" ${sortMode === 'cust' ? 'selected' : ''}>客数多い順</option>
          <option value="avg" ${sortMode === 'avg' ? 'selected' : ''}>客単価高い順</option>
        </select>
      </div>
      ${hintHtml}
      <table class="comp-table">
        <thead>
          <tr>
            <th>順位 / テナント</th>
            <th>客数</th>
            <th>売上 / 構成比</th>
            <th>客単価</th>
          </tr>
        </thead>
        <tbody>
          ${tableRowsHtml}
          <tr class="total-row">
            <td>全11店舗 合計</td>
            <td>${totalCust.toLocaleString()}人</td>
            <td>¥${totalSales.toLocaleString()}</td>
            <td>¥${totalAvg.toLocaleString()}</td>
          </tr>
        </tbody>
      </table>
    `;
  }

  function openModal() {
    finalizeThousandIfNeeded();
    const editArea = document.getElementById('tenantNameEditList');
    editArea.innerHTML = '';
    tenantNames.forEach((name, idx) => {
      const row = document.createElement('div');
      row.className = 'tenant-edit-row';
      row.innerHTML = `
        <span style="width:24px;font-weight:bold;">${idx + 1}.</span>
        <input type="text" value="${escapeHtml(name)}" onchange="onNameChange(${idx}, this.value)">
      `;
      editArea.appendChild(row);
    });
    document.getElementById('modalBackdrop').classList.add('open');
  }

  function closeModal() {
    document.getElementById('modalBackdrop').classList.remove('open');
    render();
  }

  function onNameChange(idx, val) {
    tenantNames[idx] = val.trim() || `テナント${idx + 1}`;
    saveNames();
  }

  function copyWeekTSV() {
    const weekDates = getWeekDateStrings(currentMondayStr);
    const header = ['テナント', ...DAY_LABELS.flatMap(d => [`${d}客数`, `${d}売上`])];
    const lines = [header.join('\t')];

    for (let t = 0; t < TENANT_COUNT; t++) {
      const rowVals = [tenantNames[t]];
      for (let d = 0; d < 7; d++) {
        const r = ensureDayRecord(weekDates[d], t);
        rowVals.push(r.cust ?? 0, r.sales ?? 0);
      }
      lines.push(rowVals.join('\t'));
    }

    navigator.clipboard.writeText(lines.join('\n')).then(() => {
      alert('表示中の週（月〜日）の表データをコピーしました。\nExcelやスプレッドシートにそのまま貼り付けできます。');
    });
  }

  function downloadCSV() {
    const lines = ['日付,曜日,テナント番号,テナント名,客数,売上'];
    const sortedDates = Object.keys(allData).sort();
    sortedDates.forEach(dt => {
      const dow = parseDate(dt).getDay();
      const wLabel = ['日', '月', '火', '水', '木', '金', '土'][dow];
      allData[dt].forEach((r, idx) => {
        if (r && (r.cust !== null || r.sales !== null)) {
          lines.push(`${dt},${wLabel},${idx + 1},"${tenantNames[idx].replace(/"/g, '""')}",${r.cust ?? 0},${r.sales ?? 0}`);
        }
      });
    });
    const bom = new Uint8Array([0xEF, 0xBB, 0xBF]);
    const blob = new Blob([bom, lines.join('\n')], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `テナント集計_${currentMondayStr}.csv`;
    a.click();
    URL.revokeObjectURL(url);
  }

  function escapeHtml(str) {
    return str.replace(/[&<>"']/g, m => ({
      '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
    }[m]));
  }

  render();
</script>
</body>
</html>
