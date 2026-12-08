<!DOCTYPE html>
<html lang='zh-TW'>
<head>
<title>美股小那/小道 15K 高低收計算 App (小數兩位精準版)</title>
<meta charset='utf-8'>
<meta name='viewport' content='width=device-width, initial-scale=1.0, user-scalable=no' />
<meta name="theme-color" content="#ffffff" />
<style>
    body {
        font-family: Verdana, sans-serif;
        font-size: 1.1em;
        margin: 10px;
        background-color: #f4f4f9;
        color: #333;
        padding-bottom: 110px;
    }
    h2 {
        text-align: center;
        color: #2c3e50;
        font-size: 1.5em;
        margin-bottom: 10px;
    }
    .page {
        display: none;
    }
    .active {
        display: block;
    }

    /* 頁籤導覽列樣式 (昨盤、今盤、全盤) */
    .tab-container {
        display: flex;
        gap: 6px;
        margin-bottom: 15px;
    }
    .tab-btn {
        flex: 1;
        padding: 12px 2px;
        font-size: 0.95em;
        font-weight: bold;
        background-color: #cbd5e1;
        border: none;
        border-radius: 8px;
        cursor: pointer;
        text-align: center;
        color: #475569;
    }
    .tab-btn.active-tab {
        background-color: #1e293b;
        color: white;
    }

    .market-switch {
        display: flex;
        gap: 10px;
        margin-bottom: 15px;
    }
    .market-btn {
        flex: 1;
        padding: 14px;
        font-size: 1.15em;
        font-weight: bold;
        background-color: #e2e8f0;
        border: 3px solid #cbd5e1;
        border-radius: 10px;
        cursor: pointer;
        text-align: center;
        color: #475569;
    }
    .market-btn.selected-summer {
        background-color: #ea580c;
        color: white;
        border-color: #c2410c;
    }
    .market-btn.selected-winter {
        background-color: #2563eb;
        color: white;
        border-color: #1d4ed8;
    }
    .market-btn.selected-pentatonic {
        background-color: #0d9488;
        color: white;
        border-color: #0f766e;
    }
    .market-btn.selected-month {
        background-color: #0284c7;
        color: white;
        border-color: #0369a1;
    }

    .tip-box {
        background: #e8f4fd;
        border: 1px solid #bbe1fa;
        padding: 10px;
        border-radius: 8px;
        font-size: 0.9em;
        color: #2980b9;
        margin-bottom: 15px;
        text-align: center;
    }

    .action-top-container {
        display: flex;
        gap: 10px;
        margin-bottom: 15px;
    }
    .btn-copy {
        background-color: #8e44ad;
        color: white;
        padding: 12px;
        font-size: 1.05em;
        border-radius: 8px;
        border: none;
        font-weight: bold;
        cursor: pointer;
        flex: 1;
    }
    .btn-jump {
        background-color: #d97706;
        color: white;
        padding: 12px;
        font-size: 1.05em;
        border-radius: 8px;
        border: none;
        font-weight: bold;
        cursor: pointer;
        flex: 1;
    }

    .row {
        display: none;
        gap: 6px;
        margin-bottom: 12px;
        align-items: center;
    }
    .row.visible {
        display: flex;
    }
    .time-btn {
        width: 22%;
        padding: 12px 2px;
        font-size: 0.85em;
        font-weight: bold;
        background-color: #fff;
        border: 2px solid #cbd5e1;
        border-radius: 6px;
        cursor: pointer;
        text-align: center;
        color: #1e293b;
        line-height: 1.2;
    }
    input {
        width: 24%;
        padding: 14px 4px;
        box-sizing: border-box;
        border: 2px solid #ccc;
        border-radius: 6px;
        text-align: center;
        font-size: 1.25em;
        font-weight: bold;
    }

    /* 今盤結果頁即時輸入列 */
    .today-live-entry-box {
        background: #ffffff;
        border: 2px solid #0284c7;
        border-radius: 10px;
        padding: 10px;
        margin-bottom: 12px;
        box-shadow: 0 2px 6px rgba(2, 132, 199, 0.12);
    }
    .today-live-entry-header {
        font-size: 0.88em;
        font-weight: bold;
        color: #0369a1;
        margin-bottom: 8px;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }
    .today-live-entry-row {
        display: flex;
        gap: 6px;
        align-items: center;
    }
    .today-live-time-btn {
        width: 21%;
        padding: 11px 2px;
        font-size: 0.85em;
        font-weight: bold;
        background-color: #f0f9ff;
        border: 2px solid #0284c7;
        border-radius: 6px;
        cursor: pointer;
        text-align: center;
        color: #0369a1;
        line-height: 1.2;
    }
    .today-live-input {
        width: 19%;
        padding: 11px 3px;
        box-sizing: border-box;
        border: 2px solid #cbd5e1;
        border-radius: 6px;
        text-align: center;
        font-size: 1.1em;
        font-weight: bold;
    }
    .today-live-confirm-btn {
        width: 22%;
        padding: 11px 4px;
        font-size: 0.95em;
        font-weight: bold;
        background-color: #0284c7;
        color: white;
        border: none;
        border-radius: 6px;
        cursor: pointer;
    }

    /* 放大底部固定列 */
    .btn-container {
        position: fixed;
        bottom: 0;
        left: 0;
        width: 100%;
        background: #f4f4f9;
        padding: 12px 10px;
        box-sizing: border-box;
        display: flex;
        gap: 6px;
        box-shadow: 0 -4px 12px rgba(0,0,0,0.15);
        z-index: 100;
        align-items: center;
    }
    .btn-container button {
        padding: 14px 6px;
        font-size: 1.05em;
        border-radius: 8px;
        font-weight: bold;
        cursor: pointer;
        border: none;
        color: white;
    }
    .btn-container input {
        padding: 12px 4px;
        font-size: 1.1em;
        border: 2px solid #cbd5e1;
        border-radius: 8px;
        text-align: center;
        font-weight: bold;
    }

    .btn-calc { background-color: #27ae60; }
    .btn-clear { background-color: #e74c3c; }
    .btn-back { background-color: #2980b9; }
    
    .filter-container {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 8px;
        margin-bottom: 15px;
    }
    .btn-filter {
        padding: 10px 2px;
        font-size: 0.95em;
        border-radius: 8px;
        border: none;
        font-weight: bold;
        cursor: pointer;
        color: white;
        text-align: center;
    }
    .btn-filter-red { background-color: #e74c3c; }
    .btn-filter-green { background-color: #27ae60; }
    .btn-filter-time { background-color: #0284c7; }
    .btn-filter-reset { background-color: #64748b; }

    .table-wrapper {
        width: 100%;
        margin-top: 10px;
        background: white;
        border-radius: 8px;
        box-shadow: 0 2px 6px rgba(0,0,0,0.05);
        overflow-x: auto;
    }

    table {
        width: 100%;
        border-collapse: collapse;
        min-width: 640px;
    }
    th, td {
        border: 2px solid #ddd;
        padding: 8px 3px;
        text-align: center;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

    /* 今盤資料淺藍框線區隔 */
    tr.today-session-highlight td {
        background-color: #f0f9ff;
        border-top: 2px solid #38bdf8;
        border-bottom: 2px solid #38bdf8;
    }
    tr.today-session-highlight td:first-child {
        border-left: 3px solid #0284c7;
    }
    tr.today-session-highlight td:last-child {
        border-right: 3px solid #0284c7;
    }

    /* 全盤資料淺紫框線區隔 */
    tr.fullday-session-highlight td {
        background-color: #faf5ff;
        border-top: 2px solid #c084fc;
        border-bottom: 2px solid #c084fc;
    }
    tr.fullday-session-highlight td:first-child {
        border-left: 3px solid #9333ea;
    }
    tr.fullday-session-highlight td:last-child {
        border-right: 3px solid #9333ea;
    }
    
    th.col-time, td.col-time {
        width: 12%;
        font-size: 0.7em;
        color: #444;
        padding: 6px 1px;
        line-height: 1.3;
        cursor: pointer;
        user-select: none;
    }
    td.col-time.multi-selected {
        background-color: #fde047 !important;
        border: 3px solid #ca8a04 !important;
        font-weight: bold;
    }
    
    th.col-data, td.col-data {
        width: 15.5%;
        font-size: 1.08em;
        font-weight: bold;
        cursor: pointer;
    }
    th.col-data, td.col-data {
        background-color: #ffffff;
    }
    tr.today-session-highlight td.col-data {
        background-color: #f0f9ff;
    }
    tr.fullday-session-highlight td.col-data {
        background-color: #faf5ff;
    }
    th.col-data:hover, td.col-data:hover {
        background-color: #e0f2fe;
    }

    th.col-diff, td.col-diff {
        width: 10%;
        font-size: 0.85em;
        color: #1d4ed8;
        font-weight: bold;
        cursor: pointer;
        background-color: #f8fafc;
    }
    tr.today-session-highlight td.col-diff {
        background-color: #e0f2fe;
    }
    tr.fullday-session-highlight td.col-diff {
        background-color: #f3e8ff;
    }
    th.col-diff:hover, td.col-diff:hover {
        background-color: #bfdbfe;
    }

    th.col-hidden-rev, td.col-hidden-rev {
        width: 13%;
        font-size: 0.9em;
        font-weight: bold;
        background-color: #f1f5f9;
        cursor: pointer;
    }
    tr.today-session-highlight td.col-hidden-rev {
        background-color: #e0f2fe;
    }
    tr.fullday-session-highlight td.col-hidden-rev {
        background-color: #f3e8ff;
    }
    th.col-hidden-rev:hover, td.col-hidden-rev:hover {
        background-color: #e2e8f0;
    }

    th {
        background-color: #f2f2f2;
        cursor: pointer;
        user-select: none;
    }
    .duplicate-highlight {
        font-weight: bold;
        border: 3px solid #000 !important;
        background-color: #fff9c4;
    }
    
    .sequence-compare-highlight {
        background-color: #fed7aa !important;
        border: 3px solid #ea580c !important;
    }

    .closest-search-highlight {
        background-color: #fde047 !important;
        border: 3px solid #ca8a04 !important;
        animation: pulseHighlight 1s infinite alternate;
    }
    @keyframes pulseHighlight {
        from { background-color: #fde047; }
        to { background-color: #fef08a; }
    }

    .modal-overlay {
        display: none;
        position: fixed;
        top: 0; left: 0; width: 100%; height: 100%;
        background: rgba(0,0,0,0.6);
        z-index: 999;
        justify-content: center;
        align-items: center;
    }
    
    .modal-content {
        background: white;
        padding: 22px;
        border-radius: 12px;
        width: 88%;
        max-width: 440px;
        max-height: 85vh;
        overflow-y: auto;
        font-size: 1.15em;
    }
    .modal-content h3 {
        text-align: center;
        margin-top: 0;
        font-size: 1.35em;
    }

    .today-star-badge {
        display: inline-block;
        margin-left: 6px;
        padding: 1px 6px;
        background-color: #fef08a;
        border: 1px solid #eab308;
        color: #854d0e;
        border-radius: 4px;
        font-size: 0.82em;
        font-weight: bold;
        vertical-align: middle;
    }

    .time-grid {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 10px;
        margin-bottom: 15px;
    }
    .time-option {
        padding: 10px 4px;
        font-size: 0.92em;
        font-weight: bold;
        background-color: #f8fafc;
        border: 2px solid #cbd5e1;
        border-radius: 8px;
        text-align: center;
        cursor: pointer;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        line-height: 1.25;
    }
    .time-option.last-used {
        background-color: #eff6ff;
        border: 3px solid #3b82f6;
        color: #1d4ed8;
    }
    .time-option.selected-filter {
        background-color: #dbeafe !important;
        border: 3px solid #2563eb !important;
        color: #1e40af;
    }
    .last-used-badge {
        font-size: 0.65em;
        background: #3b82f6;
        color: white;
        padding: 1px 4px;
        border-radius: 4px;
        margin-top: 2px;
    }

    .close-modal {
        background-color: #64748b;
        color: white;
        width: 100%;
        padding: 12px;
        border: none;
        border-radius: 6px;
        font-size: 1.1em;
        margin-top: 10px;
        cursor: pointer;
        font-weight: bold;
    }

    .btn-switch-penta {
        background-color: #0d9488;
        color: white;
        width: 100%;
        padding: 12px;
        border: none;
        border-radius: 8px;
        font-size: 1.08em;
        margin-top: 10px;
        cursor: pointer;
        font-weight: bold;
    }

    #calcResultBox {
        background: #f8f9f9;
        border: 2px dashed #bdc3c7;
        padding: 15px;
        border-radius: 8px;
        margin-bottom: 15px;
        line-height: 1.6;
        text-align: left;
    }
    
    #toast {
        visibility: hidden;
        min-width: 200px;
        background-color: #333;
        color: #fff;
        text-align: center;
        border-radius: 6px;
        padding: 12px;
        position: fixed;
        z-index: 2000;
        left: 50%;
        bottom: 30px;
        transform: translateX(-50%);
        font-size: 1em;
    }
    #toast.show {
        visibility: visible;
        animation: fadein 0.3s, fadeout 0.3s 1.2s;
    }
    @keyframes fadein { from {bottom: 0; opacity: 0;} to {bottom: 30px; opacity: 1;} }
    @keyframes fadeout { from {bottom: 30px; opacity: 1;} to {bottom: 0; opacity: 0;} }

    .pentatonic-container {
        display: none;
        background: white;
        padding: 20px;
        border-radius: 12px;
        box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        margin-bottom: 20px;
    }
    .pentatonic-container.active {
        display: block;
    }
    .penta-input-group {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 12px;
        font-size: 1.15em;
        font-weight: bold;
    }
    .penta-input-group input {
        width: 60%;
        font-size: 1.5em;
        padding: 16px;
        border: 2px solid #ccc;
        border-radius: 8px;
        text-align: center;
        font-weight: bold;
    }
    .penta-results {
        margin-top: 15px;
        background: #f0fdf4;
        border: 2px solid #bbf7d0;
        padding: 15px;
        border-radius: 8px;
        line-height: 1.8;
    }
    .penta-dual-layout {
        display: flex;
        gap: 10px;
        margin-top: 12px;
    }
    .penta-side-box {
        flex: 1;
        background: #ffffff;
        border: 2px solid #cbd5e1;
        border-radius: 8px;
        padding: 12px;
        line-height: 1.7;
        font-size: 0.95em;
    }
    .copyable-result {
        cursor: pointer;
    }
</style>
</head>
<body>

    <!-- 頁面一：輸入頁面 -->
    <div id="inputPage" class="page active">
        <!-- 頂端三組分頁：昨盤 / 今盤 / 全盤 -->
        <div class="tab-container">
            <button type="button" id="tabBtn1" class="tab-btn active-tab" onclick="switchPageTab(1)">📅 昨盤</button>
            <button type="button" id="tabBtn2" class="tab-btn" onclick="switchPageTab(2)">📅 今盤</button>
            <button type="button" id="tabBtn3" class="tab-btn" onclick="switchPageTab(3)"> 全盤 </button>
        </div>

        <h2 id="marketSwitchTitle">美股 15K 時制 / 功能</h2>
        <div id="marketSwitchContainer" class="market-switch" style="display: grid; grid-template-columns: repeat(3, 1fr);">
            <button type="button" id="summerMarketBtn" class="market-btn selected-summer" onclick="setMarketType('summer')">☀️ 夏令 15K</button>
            <button type="button" id="winterMarketBtn" class="market-btn" onclick="setMarketType('winter')">❄️ 冬令 15K</button>
            <button type="button" id="pentatonicMarketBtn" class="market-btn" onclick="setMarketType('pentatonic')">📊 五線譜計算</button>
        </div>

        <div id="pentatonicPanel" class="pentatonic-container">
            <h3 style="color:#0f766e; margin-top:0; text-align:center;">五線譜計算器 (任填兩項即自動回推)</h3>
            <div class="tip-box">
                💡 請在下方任選<b>兩個選項</b>輸入數字（高、次高、次低、低），或直接在任一格貼上數字，系統將自動推導並計算綠盤與紅盤結果（精確至小數點下兩位）。
            </div>
            <div class="penta-input-group">
                <span>高 (A)：</span>
                <input type="text" inputmode="decimal" id="pentaHigh" class="penta-input" placeholder="可選填 / 貼上" oninput="calculatePentatonic()">
            </div>
            <div class="penta-input-group">
                <span>次高 (B)：</span>
                <input type="text" inputmode="decimal" id="pentaSubHigh" class="penta-input" placeholder="可選填 / 貼上" oninput="calculatePentatonic()">
            </div>
            <div class="penta-input-group">
                <span>次低 (C)：</span>
                <input type="text" inputmode="decimal" id="pentaSubLow" class="penta-input" placeholder="可選填 / 貼上" oninput="calculatePentatonic()">
            </div>
            <div class="penta-input-group">
                <span>低 (D)：</span>
                <input type="text" inputmode="decimal" id="pentaLow" class="penta-input" placeholder="可選填 / 貼上" oninput="calculatePentatonic()">
            </div>

            <div id="pentaResultsArea" class="penta-results" style="display:none;"></div>

            <button class="btn-clear" style="margin-top:15px; width:100%;" onclick="clearPentatonicInputs()">清除輸入</button>
        </div>

        <div id="standardInputSection">
            <div class="tip-box">
                💡 <b>美股小那 / 小道 15K（小數點下兩位精準版）</b>：支援直接貼上一整排高低收數字（如 26801.50），所有計算結果保留小數點下兩位。
            </div>

            <div class="action-top-container">
                <button class="btn-copy" onclick="copyInputData()">📋 複製目前分頁輸入數字</button>
                <button class="btn-jump" onclick="jumpToFirstUnfilled()">⚡ 快速跳至未輸入欄位</button>
            </div>

            <h2 id="sectionTitle" style="font-size:1.2em; color:#555;">☀️ 夏令 15K：請依序輸入高低收</h2>
            <div id="inputContainer"></div>
        </div>
        
        <div class="btn-container" id="mainBtnContainer">
            <button class="btn-calc" id="startCalcAllBtn" style="flex: 1.5;" onclick="calculateData()">開始計算全部 (三組盤勢)</button>
            <button class="btn-clear" style="flex: 1.2;" onclick="clearInputs()">一鍵清除目前分頁</button>
            <button class="btn-back" style="flex: 0.8; background-color: #d97706;" onclick="scrollToTop()">⬆️頂端</button>
        </div>
    </div>

    <!-- 頁面二：結果頁面 -->
    <div id="resultPage" class="page">
        <h2 id="resultTitle">計算結果</h2>
        
        <!-- 結果頁上方的五組分頁 -->
        <div class="tab-container" style="margin-bottom: 12px; display: grid; grid-template-columns: repeat(5, 1fr); gap: 4px;">
            <button type="button" id="resultTabBtn1" class="tab-btn" onclick="switchResultTab(1)">📅 昨盤</button>
            <button type="button" id="resultTabBtn2" class="tab-btn" onclick="switchResultTab(2)">📅 今盤</button>
            <button type="button" id="resultTabBtn3" class="tab-btn active-tab" onclick="switchResultTab(3)">📈 全部 15K</button>
            <button type="button" id="resultTabBtn4" class="tab-btn" onclick="switchResultTab(4)">🗓️ 月份K</button>
            <button type="button" id="resultTabBtn5" class="tab-btn" onclick="switchResultTab(5)">📊 昨今 15K</button>
        </div>

        <!-- 頂部按鈕區 -->
        <div class="filter-container" style="grid-template-columns: repeat(5, 1fr);">
            <button class="btn-filter btn-filter-red" onclick="filterData('red')">🔴 紅盤</button>
            <button class="btn-filter btn-filter-green" onclick="filterData('green')">🟢 綠盤</button>
            <button class="btn-filter btn-back" style="padding: 10px 2px; font-size: 0.9em;" onclick="goBack()">🔙 返回輸入</button>
            <button class="btn-filter btn-filter-reset" onclick="filterData('all')">🔄 還原</button>
            <button class="btn-filter btn-filter-time" onclick="openTimeFilterModal()">⏱️ 時間篩選</button>
        </div>

        <!-- 今盤結果專屬即時輸入區 -->
        <div id="todayLiveEntrySection" class="today-live-entry-box" style="display:none;">
            <div class="today-live-entry-header">
                <span>⚡ 今盤即時輸入（同步寫入首頁並即時計算）</span>
                <span id="todayLiveTargetHint" style="font-size:0.85em; color:#0284c7;"></span>
            </div>
            <div class="today-live-entry-row">
                <button type="button" id="todayLiveTimeBtn" class="today-live-time-btn" onclick="openTodayLiveTimeModal()">時間</button>
                <input type="text" inputmode="decimal" id="todayLiveHigh" class="today-live-input" placeholder="高">
                <input type="text" inputmode="decimal" id="todayLiveLow" class="today-live-input" placeholder="低">
                <input type="text" inputmode="decimal" id="todayLiveClose" class="today-live-input" placeholder="收">
                <button type="button" class="today-live-confirm-btn" onclick="submitTodayLiveEntry()">確定</button>
            </div>
        </div>

        <div id="resultContainer"></div>
        
        <!-- 底部固定區 -->
        <div class="btn-container">
            <button class="btn-back" style="flex: 1; background-color: #d97706;" onclick="scrollToTop()">⬆️頂端</button>
            <button class="btn-clear" style="flex: 1.1; background-color: #64748b;" onclick="scrollToBottom()">⬇️底部</button>
            <button class="btn-calc" style="flex: 1.2; background-color: #27ae60;" onclick="executeMultiSelectCalc()">📊計算</button>
            <input type="text" inputmode="decimal" id="closestSearchInput" placeholder="搜尋" oninput="recordLastSearchedValue()" onkeydown="handleSearchKeydown(event)" style="flex: 1.2;">
            <button class="btn-calc" style="flex: 0.8; background-color: #0284c7;" onclick="searchClosestValueInSortedColumn()">🔍</button>
        </div>
    </div>

    <!-- 時間選擇彈跳視窗 (輸入用) -->
    <div id="timeModal" class="modal-overlay">
        <div class="modal-content" style="font-size:1.1em;">
            <h3 id="modalTitle">選擇 15K 時間</h3>
            <div class="time-grid" id="timeGrid"></div>
            <button class="close-modal" onclick="closeTimeModal()">取消</button>
        </div>
    </div>

    <!-- 循環群組多選篩選彈跳視窗 (結果頁面用) -->
    <div id="timeFilterModal" class="modal-overlay">
        <div class="modal-content" style="font-size:1.1em;">
            <h3 id="timeFilterModalHeader">選擇要顯示的循環群組</h3>
            <div id="timeFilterActions" style="display:flex; gap:10px; margin-bottom:12px;">
                <button type="button" style="background:#27ae60; color:white; padding:8px; border-radius:6px; font-size:0.9em;" onclick="selectAllTimeFilters(true)">全部要</button>
                <button type="button" style="background:#e74c3c; color:white; padding:8px; border-radius:6px; font-size:0.9em;" onclick="selectAllTimeFilters(false)">全不要</button>
            </div>
            <div class="time-grid" id="timeFilterGrid"></div>
            <button class="close-modal" onclick="applyTimeFilter()">確認篩選</button>
        </div>
    </div>

    <!-- 第三視窗：詳細計算與定位點計算器 -->
    <div id="calcModal" class="modal-overlay">
        <div class="modal-content">
            <h3 id="calcModalTitle">詳細計算結果</h3>
            <div id="calcResultBox">載入中...</div>
            <button class="close-modal" onclick="closeCalcModal()">關閉</button>
        </div>
    </div>

    <!-- 多選統計結果視窗 (支援長按複製) -->
    <div id="multiSelectStatsModal" class="modal-overlay">
        <div class="modal-content">
            <h3 style="color:#2563eb; margin-top:0;">📊 選取內容綜合計算結果</h3>
            <div id="multiSelectStatsBox" style="font-size: 0.96em; line-height: 1.85; background:#f8fafc; padding:14px; border-radius:8px; border:1px solid #cbd5e1; font-family: monospace;">載入中...</div>
            <button type="button" class="btn-switch-penta" onclick="openPentatonicWindowFromStats()">📈 五線譜計算</button>
            <div style="font-size:0.8em; color:#64748b; text-align:center; margin-top:10px;">💡 長按或點擊下方任一數值即可複製</div>
            <button class="close-modal" onclick="closeMultiSelectModal()">關閉</button>
        </div>
    </div>

    <!-- 五線譜即時計算視窗 -->
    <div id="pentatonicWindowModal" class="modal-overlay">
        <div class="modal-content">
            <h3 style="color:#0f766e; margin-top:0;">📈 五線譜即時計算視窗</h3>
            <div class="tip-box" style="margin-bottom:12px;">
                💡 可在任一欄位直接<b>貼上</b>數字（支援多筆自動依序填入），或輸入任意兩項即自動即時計算。
            </div>
            <div style="display:flex; gap:8px; margin-bottom:12px;">
                <button type="button" class="btn-copy" style="padding:10px; font-size:0.95em;" onclick="pasteToPentatonicFromClipboard()">📋 貼上剪貼簿</button>
                <button type="button" class="btn-clear" style="padding:10px; font-size:0.95em; flex:0.7;" onclick="clearPentatonicWindow()">🗑️ 清除</button>
            </div>
            <div class="penta-input-group" style="margin-bottom:8px;">
                <span>高 (A)：</span>
                <input type="text" inputmode="decimal" id="winPentaHigh" class="penta-input" placeholder="輸入或貼上" oninput="calculatePentatonicWindow()" style="width:58%; font-size:1.25em; padding:10px;">
            </div>
            <div class="penta-input-group" style="margin-bottom:8px;">
                <span>次高 (B)：</span>
                <input type="text" inputmode="decimal" id="winPentaSubHigh" class="penta-input" placeholder="輸入或貼上" oninput="calculatePentatonicWindow()" style="width:58%; font-size:1.25em; padding:10px;">
            </div>
            <div class="penta-input-group" style="margin-bottom:8px;">
                <span>次低 (C)：</span>
                <input type="text" inputmode="decimal" id="winPentaSubLow" class="penta-input" placeholder="輸入或貼上" oninput="calculatePentatonicWindow()" style="width:58%; font-size:1.25em; padding:10px;">
            </div>
            <div class="penta-input-group" style="margin-bottom:10px;">
                <span>低 (D)：</span>
                <input type="text" inputmode="decimal" id="winPentaLow" class="penta-input" placeholder="輸入或貼上" oninput="calculatePentatonicWindow()" style="width:58%; font-size:1.25em; padding:10px;">
            </div>

            <div id="winPentaIndicatorBar" style="background:#f0fdfa; border:2px solid #5eead4; color:#0f766e; padding:10px 12px; border-radius:8px; font-weight:bold; margin-bottom:10px;">
                1:1 指標：---
            </div>

            <div id="winPentaResultsArea" class="penta-results" style="margin-top:0; display:block; font-size:0.95em; line-height:1.65;">
                <span style="color:#64748b;">請輸入或貼上至少兩個數字以即時運算五線譜...</span>
            </div>

            <button type="button" class="btn-back" style="width:100%; padding:12px; border:none; border-radius:8px; font-size:1.05em; margin-top:12px; cursor:pointer; font-weight:bold; color:white;" onclick="returnToMultiSelectStats()">🔙 返回選取內容綜合計算結果</button>
            <button type="button" class="close-modal" onclick="closePentatonicWindow()">關閉</button>
        </div>
    </div>

    <!-- 複製成功 Toast 提示 -->
    <div id="toast">已複製數字</div>

<script>
    const yesterdayMaxGroups = 5000;
    const todayMaxGroups = 1000;
    const fullDayMaxGroups = 1000;
    const totalGroups = yesterdayMaxGroups + todayMaxGroups + fullDayMaxGroups; // 7000
    const inputContainer = document.getElementById('inputContainer');
    let activeRowIndex = null;
    let isSelectingTodayLiveTime = false;
    let currentMarket = 'summer'; // 'summer' 夏令 15K | 'winter' 冬令 15K | 'pentatonic'
    let currentInputTab = 1;
    let currentResultTab = 3; // 1=昨盤, 2=今盤, 3=全部 15K, 4=月份K, 5=昨今 15K
    let globalRawData = [];
    let currentFilteredData = [];
    let selectedItemForCalc = null;
    let lastSelectedTime = null;
    let currentSelectedMonth = '1月';
    let lastSearchedNumericValue = null;
    let lastCalculatedRatio11 = null;

    let sortStates = { entry: 0, neutral: 0, exhausted: 0, ratio11: 0, hiddenRev: 0 };

    let selectedGroupFilters = new Set();
    let availableGroupsInResult = [];
    let multiSelectedIndices = new Set();
    let builtRowIndices = new Set();

    // 精準四捨五入至小數點下兩位工具
    function round2(val) {
        if (isNaN(val)) return val;
        return Math.round((val + Number.EPSILON) * 100) / 100;
    }

    function formatValue(val) {
        if (isNaN(val)) return val;
        const r = round2(val);
        // 若有小數點則固定顯示兩位（如 26801.50、26794.25），純整數則顯示整數
        return Number.isInteger(r) ? r.toString() : r.toFixed(2);
    }

    function formatDiffValue(val) {
        if (isNaN(val)) return val;
        const r = round2(val);
        return Number.isInteger(r) ? r.toString() : r.toFixed(2);
    }

    // 產生 15 分鐘序列工具 (起訖時間皆包含，支援跨午夜)
    function generate15MinSlots(startHM, endHM) {
        const [sh, sm] = startHM.split(':').map(Number);
        const [eh, em] = endHM.split(':').map(Number);
        let cur = sh * 60 + sm;
        let end = eh * 60 + em;
        if (end < cur) end += 24 * 60;
        const list = [];
        for (let m = cur; m <= end; m += 15) {
            const norm = m % (24 * 60);
            const hh = String(Math.floor(norm / 60)).padStart(2, '0');
            const mm = String(norm % 60).padStart(2, '0');
            list.push(`${hh}:${mm}`);
        }
        return list;
    }

    // 美股夏令（06:00 開盤 ~ 隔日 04:45 最後一根 15K）與冬令（07:00 開盤 ~ 隔日 05:45 最後一根 15K）
    const summer15KTimes = generate15MinSlots("06:00", "04:45");
    const winter15KTimes = generate15MinSlots("07:00", "05:45");

    function getActive15KList() {
        return currentMarket === 'winter' ? winter15KTimes : summer15KTimes;
    }

    function getSessionOpenTime() {
        return currentMarket === 'winter' ? "22:30" : "21:30";
    }

    const circledNums = ["①", "②", "③", "④", "⑤", "⑥", "⑦", "⑧", "⑨", "⑩", "⑪", "⑫", "⑬", "⑭", "⑮", "⑯", "⑰", "⑘", "⑙", "⑳"];

    const cycleColorStyles = [
        { bg: "#e2e8f0", color: "#334155", border: "#cbd5e1" },
        { bg: "#dbeafe", color: "#1e40af", border: "#bfdbfe" },
        { bg: "#dcfce7", color: "#166534", border: "#bbf7d0" },
        { bg: "#fef9c3", color: "#854d0e", border: "#fde047" },
        { bg: "#fee2e2", color: "#991b1b", border: "#fecaca" },
        { bg: "#f3e8ff", color: "#6b21a8", border: "#e9d5ff" },
        { bg: "#ffedd5", color: "#9a3412", border: "#fed7aa" },
        { bg: "#ccfbf1", color: "#115e59", border: "#99f6e4" }
    ];

    const monthColorMap = {
        "1月": { bg: "#e2e8f0", color: "#334155", border: "#cbd5e1" },
        "2月": { bg: "#dbeafe", color: "#1e40af", border: "#bfdbfe" },
        "3月": { bg: "#dcfce7", color: "#166534", border: "#bbf7d0" },
        "4月": { bg: "#fef9c3", color: "#854d0e", border: "#fde047" },
        "5月": { bg: "#fee2e2", color: "#991b1b", border: "#fecaca" },
        "6月": { bg: "#f3e8ff", color: "#6b21a8", border: "#e9d5ff" },
        "7月": { bg: "#ffedd5", color: "#9a3412", border: "#fed7aa" },
        "8月": { bg: "#ccfbf1", color: "#115e59", border: "#99f6e4" },
        "9月": { bg: "#fce7f3", color: "#9d174d", border: "#fbcfe8" },
        "10月": { bg: "#fae8ff", color: "#701a75", border: "#f5d0fe" },
        "11月": { bg: "#fef3c7", color: "#78350f", border: "#fde68a" },
        "12月": { bg: "#ccfbf1", color: "#0f766e", border: "#99f6e4" }
    };

    function getTabRange(tabNum) {
        if (tabNum === 1) {
            return { startIdx: 1, endIdx: yesterdayMaxGroups };
        } else if (tabNum === 2) {
            return { startIdx: yesterdayMaxGroups + 1, endIdx: yesterdayMaxGroups + todayMaxGroups };
        } else {
            return { startIdx: yesterdayMaxGroups + todayMaxGroups + 1, endIdx: totalGroups };
        }
    }

    function getTabIndexFromRow(rowIndex) {
        if (rowIndex <= yesterdayMaxGroups) return 0; // 昨盤
        if (rowIndex <= yesterdayMaxGroups + todayMaxGroups) return 1; // 今盤
        return 2; // 全盤
    }

    function createRowElement(i, isVisible) {
        let row = document.createElement('div');
        row.className = isVisible ? 'row visible' : 'row';
        row.id = `row-${i}`;
        row.innerHTML = `
            <button type="button" class="time-btn" id="time-btn-${i}" onclick="openTimeModal(${i})">時間</button>
            <input type="text" inputmode="decimal" placeholder="高" class="high-${i}" data-index="${i}" data-type="high">
            <input type="text" inputmode="decimal" placeholder="低" class="low-${i}" data-index="${i}" data-type="low">
            <input type="text" inputmode="decimal" placeholder="收" class="close-${i}" data-index="${i}" data-type="close">
        `;
        return row;
    }

    function ensureRowExists(index, isVisible) {
        if (index < 1 || index > totalGroups) return null;
        let existing = document.getElementById(`row-${index}`);
        if (existing) {
            if (isVisible) existing.classList.add('visible');
            return existing;
        }
        let row = createRowElement(index, isVisible);
        if (builtRowIndices.size === 0) {
            inputContainer.appendChild(row);
        } else {
            let inserted = false;
            for (let existingIdx of Array.from(builtRowIndices).sort((a, b) => a - b)) {
                if (existingIdx > index) {
                    let refNode = document.getElementById(`row-${existingIdx}`);
                    if (refNode) {
                        inputContainer.insertBefore(row, refNode);
                        inserted = true;
                        break;
                    }
                }
            }
            if (!inserted) {
                inputContainer.appendChild(row);
            }
        }
        builtRowIndices.add(index);
        return row;
    }

    function ensureRowsRangeExists(startIdx, endIdx, defaultVisibleCount) {
        let frag = document.createDocumentFragment();
        let addedAny = false;
        for (let i = startIdx; i <= endIdx; i++) {
            if (!document.getElementById(`row-${i}`)) {
                let isVis = (i < startIdx + defaultVisibleCount);
                frag.appendChild(createRowElement(i, isVis));
                builtRowIndices.add(i);
                addedAny = true;
            }
        }
        if (addedAny) {
            let insertedBefore = null;
            for (let existingIdx of Array.from(builtRowIndices).sort((a, b) => a - b)) {
                if (existingIdx > endIdx) {
                    insertedBefore = document.getElementById(`row-${existingIdx}`);
                    break;
                }
            }
            if (insertedBefore) {
                inputContainer.insertBefore(frag, insertedBefore);
            } else {
                inputContainer.appendChild(frag);
            }
        }
    }

    function setMarketType(type) {
        currentMarket = type;
        const summerBtn = document.getElementById('summerMarketBtn');
        const winterBtn = document.getElementById('winterMarketBtn');
        const pentaBtn = document.getElementById('pentatonicMarketBtn');
        const sectionTitle = document.getElementById('sectionTitle');
        const standardInputSection = document.getElementById('standardInputSection');
        const pentatonicPanel = document.getElementById('pentatonicPanel');
        const mainBtnContainer = document.getElementById('mainBtnContainer');
        const tabContainer = document.querySelector('.tab-container');

        if (summerBtn) summerBtn.className = "market-btn";
        if (winterBtn) winterBtn.className = "market-btn";
        if (pentaBtn) pentaBtn.className = "market-btn";

        if (type === 'summer') {
            if (summerBtn) summerBtn.className = "market-btn selected-summer";
            sectionTitle.innerText = "☀️ 夏令 15K（開盤 21:30）：請依序輸入高低收";
            standardInputSection.style.display = "block";
            pentatonicPanel.classList.remove('active');
            mainBtnContainer.style.display = "flex";
            tabContainer.style.display = "flex";
        } else if (type === 'winter') {
            if (winterBtn) winterBtn.className = "market-btn selected-winter";
            sectionTitle.innerText = "❄️ 冬令 15K（開盤 22:30）：請依序輸入高低收";
            standardInputSection.style.display = "block";
            pentatonicPanel.classList.remove('active');
            mainBtnContainer.style.display = "flex";
            tabContainer.style.display = "flex";
        } else if (type === 'pentatonic') {
            if (pentaBtn) pentaBtn.className = "market-btn selected-pentatonic";
            standardInputSection.style.display = "none";
            pentatonicPanel.classList.add('active');
            mainBtnContainer.style.display = "none";
            tabContainer.style.display = "none";
        }
        syncTodayLiveEntrySection();
    }

    function setMonthType(monthStr) {
        currentSelectedMonth = monthStr;
        updateMarketSwitchUI();
    }

    function updateMarketSwitchUI() {
        const titleElem = document.getElementById('marketSwitchTitle');
        const container = document.getElementById('marketSwitchContainer');
        const standardInputSection = document.getElementById('standardInputSection');
        const pentatonicPanel = document.getElementById('pentatonicPanel');
        const mainBtnContainer = document.getElementById('mainBtnContainer');
        const tabContainer = document.querySelector('.tab-container');
        const sectionTitle = document.getElementById('sectionTitle');

        if (currentInputTab === 3) {
            titleElem.innerText = "選擇月份 (全盤)";
            container.style.gridTemplateColumns = "repeat(4, 1fr)";
            container.innerHTML = "";
            standardInputSection.style.display = "block";
            pentatonicPanel.classList.remove('active');
            mainBtnContainer.style.display = "flex";
            tabContainer.style.display = "flex";
            sectionTitle.innerText = `全盤 (${currentSelectedMonth})：請依序輸入高低收`;

            for (let m = 1; m <= 12; m++) {
                let mStr = `${m}月`;
                let btn = document.createElement('button');
                btn.type = "button";
                btn.className = (currentSelectedMonth === mStr) ? "market-btn selected-month" : "market-btn";
                btn.innerText = mStr;
                btn.onclick = () => setMonthType(mStr);
                container.appendChild(btn);
            }
        } else {
            titleElem.innerText = "美股 15K 時制 / 功能";
            container.style.gridTemplateColumns = "repeat(3, 1fr)";
            container.innerHTML = `
                <button type="button" id="summerMarketBtn" class="market-btn ${currentMarket === 'summer' ? 'selected-summer' : ''}" onclick="setMarketType('summer')">☀️ 夏令 15K</button>
                <button type="button" id="winterMarketBtn" class="market-btn ${currentMarket === 'winter' ? 'selected-winter' : ''}" onclick="setMarketType('winter')">❄️ 冬令 15K</button>
                <button type="button" id="pentatonicMarketBtn" class="market-btn ${currentMarket === 'pentatonic' ? 'selected-pentatonic' : ''}" onclick="setMarketType('pentatonic')">📊 五線譜計算</button>
            `;
            setMarketType(currentMarket);
        }
    }

    function switchPageTab(tabNum) {
        currentInputTab = tabNum;
        document.getElementById('tabBtn1').className = tabNum === 1 ? 'tab-btn active-tab' : 'tab-btn';
        document.getElementById('tabBtn2').className = tabNum === 2 ? 'tab-btn active-tab' : 'tab-btn';
        document.getElementById('tabBtn3').className = tabNum === 3 ? 'tab-btn active-tab' : 'tab-btn';

        updateMarketSwitchUI();

        let { startIdx, endIdx } = getTabRange(tabNum);
        ensureRowsRangeExists(startIdx, endIdx, 5);

        for (let i of builtRowIndices) {
            let rowElem = document.getElementById(`row-${i}`);
            if (!rowElem) continue;
            if (i >= startIdx && i <= endIdx) {
                let h = document.querySelector(`.high-${i}`).value;
                let l = document.querySelector(`.low-${i}`).value;
                let c = document.querySelector(`.close-${i}`).value;
                let t = document.getElementById(`time-btn-${i}`).innerText;
                if (h !== "" || l !== "" || c !== "" || (t && t !== "時間") || i < startIdx + 5) {
                    rowElem.classList.add('visible');
                } else {
                    rowElem.classList.remove('visible');
                }
            } else {
                rowElem.classList.remove('visible');
            }
        }
    }

    function updateResultTabButtons(tabNum) {
        for (let t = 1; t <= 5; t++) {
            let btn = document.getElementById(`resultTabBtn${t}`);
            if (btn) btn.className = (tabNum === t) ? 'tab-btn active-tab' : 'tab-btn';
        }
        syncTodayLiveEntrySection();
    }

    function getNextTodayRowIndex() {
        const { startIdx, endIdx } = getTabRange(2);
        let lastFilledRow = null;
        for (let i = startIdx; i <= endIdx; i++) {
            const hBtn = document.querySelector(`.high-${i}`);
            const lBtn = document.querySelector(`.low-${i}`);
            const cBtn = document.querySelector(`.close-${i}`);
            const tBtn = document.getElementById(`time-btn-${i}`);
            const hasH = hBtn && hBtn.value.trim() !== '';
            const hasL = lBtn && lBtn.value.trim() !== '';
            const hasC = cBtn && cBtn.value.trim() !== '';
            const hasT = tBtn && tBtn.innerText.trim() !== '' && tBtn.innerText.trim() !== '時間';
            if (hasH || hasL || hasC || hasT) {
                lastFilledRow = i;
            }
        }
        const nextIdx = lastFilledRow ? Math.min(endIdx, lastFilledRow + 1) : startIdx;
        return { startIdx, endIdx, lastFilledRow, nextIdx };
    }

    function computeNext15KTimeAfter(prevTimeStr) {
        const list = getActive15KList();
        if (!prevTimeStr || prevTimeStr === '時間') return list[0];
        const clean = prevTimeStr.includes('\n') ? prevTimeStr.split('\n')[0].trim() : prevTimeStr.trim();
        const idx = list.indexOf(clean);
        if (idx !== -1 && idx + 1 < list.length) {
            return list[idx + 1];
        }
        return clean;
    }

    function syncTodayLiveEntrySection() {
        const box = document.getElementById('todayLiveEntrySection');
        if (!box) return;
        if (currentResultTab !== 2) {
            box.style.display = 'none';
            return;
        }
        box.style.display = 'block';
        const { startIdx, lastFilledRow, nextIdx } = getNextTodayRowIndex();
        const relPos = nextIdx - startIdx + 1;
        const hintEl = document.getElementById('todayLiveTargetHint');
        if (hintEl) hintEl.innerText = `今盤第 ${relPos} 根 15K`;

        const timeBtn = document.getElementById('todayLiveTimeBtn');
        if (timeBtn) {
            let suggestedTime = getActive15KList()[0];
            if (lastFilledRow) {
                const prevTimeBtn = document.getElementById(`time-btn-${lastFilledRow}`);
                const prevTimeText = prevTimeBtn ? prevTimeBtn.innerText : '';
                suggestedTime = computeNext15KTimeAfter(prevTimeText);
            }
            const nextRowTimeBtn = document.getElementById(`time-btn-${nextIdx}`);
            if (nextRowTimeBtn && nextRowTimeBtn.innerText.trim() !== '' && nextRowTimeBtn.innerText.trim() !== '時間') {
                suggestedTime = nextRowTimeBtn.innerText.trim();
            }
            timeBtn.innerText = suggestedTime;
        }
    }

    function openTodayLiveTimeModal() {
        isSelectingTodayLiveTime = true;
        activeRowIndex = null;
        const timeGrid = document.getElementById('timeGrid');
        timeGrid.innerHTML = '';
        const list = getActive15KList();
        const modeLabel = currentMarket === 'winter' ? '冬令 15K' : '夏令 15K';
        document.getElementById('modalTitle').innerText = `選擇今盤 ${modeLabel} 時間`;

        list.forEach((t) => {
            let btn = document.createElement('div');
            const curVal = document.getElementById('todayLiveTimeBtn').innerText.trim();
            btn.className = (t === curVal) ? 'time-option last-used' : 'time-option';
            btn.innerHTML = `${t}`;
            btn.onclick = () => {
                document.getElementById('todayLiveTimeBtn').innerText = t;
                lastSelectedTime = t;
                isSelectingTodayLiveTime = false;
                closeTimeModal();
            };
            timeGrid.appendChild(btn);
        });

        document.getElementById('timeModal').style.display = 'flex';
    }

    function submitTodayLiveEntry() {
        const timeBtn = document.getElementById('todayLiveTimeBtn');
        const highEl = document.getElementById('todayLiveHigh');
        const lowEl = document.getElementById('todayLiveLow');
        const closeEl = document.getElementById('todayLiveClose');

        const tVal = timeBtn ? timeBtn.innerText.trim() : '時間';
        const hVal = highEl ? highEl.value.trim() : '';
        const lVal = lowEl ? lowEl.value.trim() : '';
        const cVal = closeEl ? closeEl.value.trim() : '';

        if (isNaN(parseFloat(hVal)) || isNaN(parseFloat(lVal)) || isNaN(parseFloat(cVal))) {
            alert("請完整輸入今盤的高、低、收數字！");
            return;
        }

        const { nextIdx } = getNextTodayRowIndex();
        ensureRowExists(nextIdx, true);

        const targetTimeBtn = document.getElementById(`time-btn-${nextIdx}`);
        const targetHigh = document.querySelector(`.high-${nextIdx}`);
        const targetLow = document.querySelector(`.low-${nextIdx}`);
        const targetClose = document.querySelector(`.close-${nextIdx}`);

        if (targetTimeBtn && tVal && tVal !== '時間') targetTimeBtn.innerText = tVal;
        if (targetHigh) targetHigh.value = hVal;
        if (targetLow) targetLow.value = lVal;
        if (targetClose) targetClose.value = cVal;
        checkAndShowNext(nextIdx);

        highEl.value = '';
        lowEl.value = '';
        closeEl.value = '';

        runCalculationCore(2);
        showToast(`已記錄並計算今盤 ${tVal && tVal !== '時間' ? tVal : '#' + nextIdx}`);
    }

    function switchResultTab(tabNum) {
        currentResultTab = tabNum;
        updateResultTabButtons(tabNum);
        multiSelectedIndices.clear();
        renderTable(currentFilteredData);
    }

    function jumpToFirstUnfilled() {
        let { startIdx, endIdx } = getTabRange(currentInputTab);
        ensureRowsRangeExists(startIdx, endIdx, 5);
        let targetRow = null;
        let targetInput = null;

        for (let i = startIdx; i <= endIdx; i++) {
            let t = document.getElementById(`time-btn-${i}`).innerText;
            let h = document.querySelector(`.high-${i}`).value;
            let l = document.querySelector(`.low-${i}`).value;
            let c = document.querySelector(`.close-${i}`).value;

            if (t === "時間" || h === "" || l === "" || c === "") {
                let rowElem = document.getElementById(`row-${i}`);
                rowElem.classList.add('visible');
                targetRow = rowElem;
                if (h === "") {
                    targetInput = document.querySelector(`.high-${i}`);
                } else if (l === "") {
                    targetInput = document.querySelector(`.low-${i}`);
                } else if (c === "") {
                    targetInput = document.querySelector(`.close-${i}`);
                } else {
                    targetInput = document.querySelector(`.high-${i}`);
                }
                break;
            }
        }

        if (targetRow) {
            targetRow.scrollIntoView({ behavior: 'smooth', block: 'center' });
            if (targetInput) {
                targetInput.focus();
            }
            showToast("已跳至未填寫欄位");
        } else {
            showToast("目前分頁皆已填滿！");
        }
    }

    document.addEventListener('input', function(e) {
        if (e.target.tagName === 'INPUT' && e.target.id !== 'closestSearchInput' && !e.target.id.startsWith('todayLive') && !isPentatonicElement(e.target)) {
            let cls = e.target.className;
            let match = cls.match(/([a-z]+)-(\d+)/);
            if (match) {
                let idx = parseInt(match[2], 10);
                checkAndShowNext(idx);
            }
        }
    });

    function extractNumericTokens(rawText) {
        if (!rawText) return [];
        const matches = rawText.match(/-?\d+(?:\.\d+)?/g);
        return matches ? matches.filter(tok => !isNaN(parseFloat(tok))) : [];
    }

    document.addEventListener('paste', function(e) {
        if (e.target.tagName === 'INPUT' && e.target.id !== 'closestSearchInput') {
            let clipboardData = e.clipboardData || window.clipboardData;
            let pastedData = clipboardData ? clipboardData.getData('Text') : '';
            if (!pastedData) return;

            let values = extractNumericTokens(pastedData);
            if (values.length === 0) {
                values = pastedData.trim().split(/[\r\n\t,\s]+/).filter(Boolean);
            }
            if (values.length === 0) return;

            if (isPentatonicElement(e.target)) {
                e.preventDefault();
                handlePentatonicPaste(e.target, values);
                return;
            }

            if (e.target.id && e.target.id.startsWith('todayLive')) {
                e.preventDefault();
                const order = ['todayLiveHigh', 'todayLiveLow', 'todayLiveClose'];
                const startIdx = order.indexOf(e.target.id);
                if (startIdx !== -1) {
                    for (let k = 0; k < values.length && (startIdx + k) < order.length; k++) {
                        document.getElementById(order[startIdx + k]).value = values[k];
                    }
                    showToast(`已貼上 ${Math.min(values.length, order.length - startIdx)} 個數字`);
                }
                return;
            }

            e.preventDefault();
            let startCls = e.target.className;
            let match = startCls.match(/([a-z]+)-(\d+)/);
            if (!match) return;

            let startIndex = parseInt(match[2], 10);
            let startFieldType = match[1];

            let fieldsOrder = ['high', 'low', 'close'];
            let currentFieldIdx = fieldsOrder.indexOf(startFieldType);
            let currentRowIdx = startIndex;
            let { endIdx: currentTabEnd } = getTabRange(currentInputTab);
            let maxTargetRow = Math.min(currentTabEnd, startIndex + Math.ceil(values.length / 3) + 1);
            ensureRowsRangeExists(startIndex, maxTargetRow, 5);

            values.forEach(val => {
                if (currentRowIdx > currentTabEnd) return;
                ensureRowExists(currentRowIdx, true);
                let inputElem = document.querySelector(`.${fieldsOrder[currentFieldIdx]}-${currentRowIdx}`);
                if (inputElem) {
                    inputElem.value = val;
                    let rowElem = document.getElementById(`row-${currentRowIdx}`);
                    if (rowElem) rowElem.classList.add('visible');
                }

                currentFieldIdx++;
                if (currentFieldIdx >= fieldsOrder.length) {
                    currentFieldIdx = 0;
                    currentRowIdx++;
                }
            });

            checkAndShowNext(currentRowIdx);
        }
    });

    function isPentatonicElement(el) {
        if (!el) return false;
        const id = el.id || '';
        const cls = el.className || '';
        return (
            id === 'pentaHigh' || id === 'pentaSubHigh' || id === 'pentaSubLow' || id === 'pentaLow' ||
            id === 'winPentaHigh' || id === 'winPentaSubHigh' || id === 'winPentaSubLow' || id === 'winPentaLow' ||
            cls.includes('penta-input')
        );
    }

    function handlePentatonicPaste(targetElem, values) {
        const isModalWindow = (targetElem.id || '').startsWith('winPenta');
        const pentaIDs = isModalWindow
            ? ['winPentaHigh', 'winPentaSubHigh', 'winPentaSubLow', 'winPentaLow']
            : ['pentaHigh', 'pentaSubHigh', 'pentaSubLow', 'pentaLow'];

        let startIdx = pentaIDs.indexOf(targetElem.id);
        if (startIdx === -1) return;

        let valIdx = 0;
        for (let i = startIdx; i < pentaIDs.length; i++) {
            if (valIdx < values.length) {
                document.getElementById(pentaIDs[i]).value = values[valIdx];
                valIdx++;
            }
        }
        if (isModalWindow) {
            calculatePentatonicWindow();
        } else {
            calculatePentatonic();
        }
        showToast(`已貼上 ${valIdx} 個五線譜數字`);
    }

    function pasteToPentatonicFromClipboard() {
        if (!navigator.clipboard || !navigator.clipboard.readText) {
            showToast("請直接長按下方輸入框貼上數字");
            return;
        }
        navigator.clipboard.readText().then(text => {
            const values = extractNumericTokens(text);
            if (!values || values.length === 0) {
                showToast("剪貼簿中沒有可辨識的數字");
                return;
            }
            const firstInput = document.getElementById('winPentaHigh');
            handlePentatonicPaste(firstInput, values);
        }).catch(() => {
            showToast("無法讀取剪貼簿，請長按輸入框手動貼上");
        });
    }

    function checkAndShowNext(currentIndex) {
        let h = document.querySelector(`.high-${currentIndex}`).value;
        let l = document.querySelector(`.low-${currentIndex}`).value;
        let c = document.querySelector(`.close-${currentIndex}`).value;

        let { endIdx: currentTabEnd } = getTabRange(currentInputTab);
        if ((h !== "" || l !== "" || c !== "") && currentIndex < currentTabEnd) {
            let nextRow = ensureRowExists(currentIndex + 1, true);
            if (nextRow) {
                nextRow.classList.add('visible');
            }
        }
    }

    function copyInputData() {
        let textToCopy = "";
        let count = 0;
        let { startIdx, endIdx } = getTabRange(currentInputTab);
        let tabNames = ["昨盤", "今盤", "全盤"];
        let tabName = tabNames[currentInputTab - 1];

        for (let i = startIdx; i <= endIdx; i++) {
            if (!document.getElementById(`row-${i}`)) continue;
            let h = document.querySelector(`.high-${i}`).value;
            let l = document.querySelector(`.low-${i}`).value;
            let c = document.querySelector(`.close-${i}`).value;

            if (h !== "" || l !== "" || c !== "") {
                textToCopy += `${h}\t${l}\t${c}\n`;
                count++;
            }
        }

        if (count === 0) {
            alert(`目前的「${tabName}」頁面沒有輸入任何數字可供複製！`);
            return;
        }

        navigator.clipboard.writeText(textToCopy).then(() => {
            alert(`已成功複製「${tabName}」的 ${count} 組數字！`);
        }).catch(err => {
            alert("複製失敗，請確認瀏覽器權限。");
        });
    }

    function saveDataToStorage() {
        try {
            let compactRows = [];
            for (let i of Array.from(builtRowIndices).sort((a, b) => a - b)) {
                let timeText = document.getElementById(`time-btn-${i}`).innerText;
                let hVal = document.querySelector(`.high-${i}`).value;
                let lVal = document.querySelector(`.low-${i}`).value;
                let cVal = document.querySelector(`.close-${i}`).value;
                if (hVal !== "" || lVal !== "" || cVal !== "" || (timeText && timeText !== "時間")) {
                    compactRows.push({ index: i, time: timeText, high: hVal, low: lVal, close: cVal });
                }
            }
            let formData = {
                version: 4,
                currentMarket: currentMarket,
                currentSelectedMonth: currentSelectedMonth,
                lastSelectedTime: lastSelectedTime,
                compactRows: compactRows
            };
            localStorage.setItem('us_15k_app_data_dec2', JSON.stringify(formData));
        } catch (e) {
            console.warn("儲存資料略過或空間受限", e);
        }
    }

    function loadDataFromStorage() {
        let savedData = null;
        try {
            savedData = localStorage.getItem('us_15k_app_data_dec2') || localStorage.getItem('us_15k_app_data');
        } catch (e) {
            savedData = null;
        }
        if (!savedData) return;

        try {
            let formData = JSON.parse(savedData);
            if (formData.currentMarket) setMarketType(formData.currentMarket);
            if (formData.currentSelectedMonth) currentSelectedMonth = formData.currentSelectedMonth;
            if (formData.lastSelectedTime) lastSelectedTime = formData.lastSelectedTime;

            if (Array.isArray(formData.compactRows)) {
                formData.compactRows.forEach(item => {
                    let i = item.index;
                    if (i < 1 || i > totalGroups) return;
                    ensureRowExists(i, true);
                    if (item.time && item.time !== "時間") {
                        document.getElementById(`time-btn-${i}`).innerText = item.time;
                    }
                    if (item.high !== undefined) document.querySelector(`.high-${i}`).value = item.high;
                    if (item.low !== undefined) document.querySelector(`.low-${i}`).value = item.low;
                    if (item.close !== undefined) document.querySelector(`.close-${i}`).value = item.close;
                });
            }
        } catch (e) {
            console.error("載入儲存資料失敗", e);
        }
        switchPageTab(1);
    }

    function openTimeModal(index) {
        isSelectingTodayLiveTime = false;
        activeRowIndex = index;
        const timeGrid = document.getElementById('timeGrid');
        timeGrid.innerHTML = '';

        if (currentInputTab === 3) {
            document.getElementById('modalTitle').innerText = `選擇日期 (第${index}筆 - ${currentSelectedMonth})`;

            for (let day = 1; day <= 31; day++) {
                let btn = document.createElement('div');
                let t = `${day}日`;
                let displayVal = `${currentSelectedMonth}\n${t}`;
                if (lastSelectedTime && (lastSelectedTime === t || lastSelectedTime === displayVal)) {
                    btn.className = 'time-option last-used';
                    btn.innerHTML = `${day}日<span class="last-used-badge">★ 上次</span>`;
                } else {
                    btn.className = 'time-option';
                    btn.innerHTML = `${day}日`;
                }
                btn.onclick = () => selectTime(displayVal);
                timeGrid.appendChild(btn);
            }
        } else {
            let activeList = getActive15KList();
            let seasonName = (currentMarket === 'winter') ? "冬令 15K" : "夏令 15K";
            document.getElementById('modalTitle').innerText = `選擇${seasonName}時間 (第${index}筆)`;

            let autoBtn = document.createElement('button');
            autoBtn.className = 'close-modal';
            autoBtn.style.backgroundColor = '#d97706';
            autoBtn.style.marginBottom = '12px';
            autoBtn.innerText = '⚡ 自動填入後續 15K 時間';
            autoBtn.onclick = () => autoFillTime(index);
            timeGrid.appendChild(autoBtn);

            activeList.forEach((t) => {
                let btn = document.createElement('div');
                let isOpenMark = (t === getSessionOpenTime());
                if (lastSelectedTime && t === lastSelectedTime) {
                    btn.className = 'time-option last-used';
                    btn.innerHTML = `${t}<span class="last-used-badge">★ 上次</span>`;
                } else {
                    btn.className = 'time-option';
                    btn.innerHTML = isOpenMark ? `${t}<span style="font-size:0.65em; color:#ea580c;">開盤</span>` : `${t}`;
                }
                btn.onclick = () => selectTime(t);
                timeGrid.appendChild(btn);
            });
        }

        document.getElementById('timeModal').style.display = 'flex';
    }

    function selectTime(timeStr) {
        if (activeRowIndex !== null) {
            document.getElementById(`time-btn-${activeRowIndex}`).innerText = timeStr;
            lastSelectedTime = timeStr;

            let { endIdx: currentTabEnd } = getTabRange(currentInputTab);
            if (activeRowIndex < currentTabEnd) {
                let nextRow = ensureRowExists(activeRowIndex + 1, true);
                if (nextRow) nextRow.classList.add('visible');
            }
        }
        closeTimeModal();
    }

    function autoFillTime(startIndex) {
        let activeList = getActive15KList();
        let currentBtnText = document.getElementById(`time-btn-${startIndex}`).innerText;
        let rawTime = currentBtnText.includes('\n') ? currentBtnText.split('\n')[0] : currentBtnText;
        let timeIdx = activeList.indexOf(rawTime);

        if (timeIdx === -1) {
            alert("請先在該格選擇一個起始 15K 時間！");
            return;
        }

        let currentPointer = timeIdx;
        let filledCount = 0;
        let { endIdx: currentTabEnd } = getTabRange(currentInputTab);
        let maxAutoEnd = Math.min(currentTabEnd, startIndex + activeList.length);
        ensureRowsRangeExists(startIndex, maxAutoEnd, 5);

        for (let i = startIndex; i <= currentTabEnd; i++) {
            let currentCheckingTime = activeList[currentPointer];
            ensureRowExists(i, true);
            document.getElementById(`time-btn-${i}`).innerText = currentCheckingTime;
            document.getElementById(`row-${i}`).classList.add('visible');
            filledCount++;

            currentPointer++;
            if (currentPointer >= activeList.length) {
                break;
            }
        }

        closeTimeModal();
        alert(`已成功自動填入 ${filledCount} 根後續 15K 時間！`);
    }

    function closeTimeModal() {
        document.getElementById('timeModal').style.display = 'none';
        activeRowIndex = null;
        isSelectingTodayLiveTime = false;
    }

    function computePentatonicHTML(rawHigh, rawSubHigh, rawSubLow, rawLow) {
        let valHigh = parseFloat(rawHigh);
        let valSubHigh = parseFloat(rawSubHigh);
        let valSubLow = parseFloat(rawSubLow);
        let valLow = parseFloat(rawLow);

        let enteredCount = 0;
        if (!isNaN(valHigh)) enteredCount++;
        if (!isNaN(valSubHigh)) enteredCount++;
        if (!isNaN(valSubLow)) enteredCount++;
        if (!isNaN(valLow)) enteredCount++;

        if (enteredCount < 2) {
            return null;
        }

        let A, B, C, D, midUp, middle, midDown;
        let matchedMode = "";

        if (!isNaN(valSubLow) && !isNaN(valLow) && isNaN(valHigh) && isNaN(valSubHigh)) {
            C = valSubLow;
            D = valLow;
            let midDownCalc = (C * 3) - (D * 2);
            let middleCalc = (midDownCalc * 2) - D;
            let midUpCalc = (middleCalc * 2) - midDownCalc;
            let ACalc = (middleCalc * 2) - D;
            let BCalc = (ACalc + middleCalc) / 2;

            A = ACalc; B = BCalc; C = valSubLow; D = valLow;
            midUp = midUpCalc; middle = middleCalc; midDown = midDownCalc;
            matchedMode = "已知次低、低 (CD)";
        }
        else if (!isNaN(valHigh) && !isNaN(valSubHigh) && isNaN(valSubLow) && isNaN(valLow)) {
            A = valHigh;
            B = valSubHigh;
            let midUpCalc = (B * 3) - (A * 2);
            let middleCalc = (midUpCalc * 2) - A;
            let DCalc = (middleCalc * 2) - A;
            let midDownCalc = (DCalc + middleCalc) / 2;
            let CCalc = (middleCalc + DCalc) / 2;

            midUp = midUpCalc; middle = middleCalc; midDown = midDownCalc; D = DCalc; C = CCalc;
            matchedMode = "已知高、次高 (AB)";
        }
        else {
            D = Math.min(valLow || valSubLow || 0, valHigh || valSubHigh || 0);
            A = Math.max(valHigh || valSubHigh || 0, valLow || valSubLow || 0);
            middle = (A + D) / 2;
            midUp = (A + middle) / 2;
            midDown = (middle + D) / 2;
            B = (A + midUp) / 2;
            C = (midDown + D) / 2;
            matchedMode = "通用雙點推導";
        }

        let green_highMid = (A * 2 + middle) / 3;
        let green_l1 = (A * 2 + midUp) / 3;
        let green_l2 = (midUp * 2 + middle) / 3;
        let green_l3 = (middle * 2 + midDown) / 3;
        let green_l4 = (midDown * 2 + D) / 3;

        let greenList = [
            { name: "最高", val: A },
            { name: "高中層", val: green_highMid },
            { name: "第一層", val: green_l1 },
            { name: "中上", val: midUp },
            { name: "第二層", val: green_l2 },
            { name: "中線", val: middle },
            { name: "第三層", val: green_l3 },
            { name: "中下", val: midDown },
            { name: "第四層", val: green_l4 },
            { name: "最低", val: D }
        ];
        greenList.sort((x, y) => y.val - x.val);

        let red_lowMid = (D * 2 + middle) / 3;
        let red_l1 = (D * 2 + midDown) / 3;
        let red_l2 = (midDown * 2 + middle) / 3;
        let red_l3 = (middle * 2 + midUp) / 3;
        let red_l4 = (midUp * 2 + A) / 3;

        let redList = [
            { name: "最低", val: D },
            { name: "低中層", val: red_lowMid },
            { name: "第一層", val: red_l1 },
            { name: "中下", val: midDown },
            { name: "第二層", val: red_l2 },
            { name: "中線", val: middle },
            { name: "第三層", val: red_l3 },
            { name: "中上", val: midUp },
            { name: "第四層", val: red_l4 },
            { name: "最高", val: A }
        ];
        redList.sort((x, y) => x.val - y.val);

        let formatListToHTML = (list) => {
            let str = "";
            list.forEach(item => {
                let formatted = formatValue(item.val);
                let colorStyle = "";
                if (item.name === "最高") colorStyle = "color:#dc2626; font-weight:bold;";
                else if (item.name === "最低") colorStyle = "color:#16a34a; font-weight:bold;";
                else if (item.name === "中線") colorStyle = "color:#2563eb; font-weight:bold;";
                else if (item.name === "第一層") colorStyle = "color:#9333ea; font-weight:bold;";
                else colorStyle = "color:#334155;";

                str += `• ${item.name}：<span class="copyable-result" style="${colorStyle}" onclick="copyTextDirectly('${formatted}')">${formatted}</span><br>`;
            });
            return str;
        };

        const fA = formatValue(A);
        const fMidUp = formatValue(midUp);
        const fMiddle = formatValue(middle);
        const fMidDown = formatValue(midDown);
        const fD = formatValue(D);

        return `
            <b style="color:#047857; font-size:1.08em;">📊 五線譜主計算結果 (${matchedMode})：</b><br>
            • 最高：<span class="copyable-result" style="color:#dc2626;" onclick="copyTextDirectly('${fA}')"><b>${fA}</b></span><br>
            • 中上：<span class="copyable-result" onclick="copyTextDirectly('${fMidUp}')"><b>${fMidUp}</b></span><br>
            • 中線：<span class="copyable-result" style="color:#2563eb;" onclick="copyTextDirectly('${fMiddle}')"><b>${fMiddle}</b></span><br>
            • 中下：<span class="copyable-result" onclick="copyTextDirectly('${fMidDown}')"><b>${fMidDown}</b></span><br>
            • 最低：<span class="copyable-result" style="color:#16a34a;" onclick="copyTextDirectly('${fD}')"><b>${fD}</b></span><br>

            <div class="penta-dual-layout">
                <div class="penta-side-box">
                    <b style="color:#16a34a;">🟢 綠盤 (由大到小)</b><br><br>
                    ${formatListToHTML(greenList)}
                </div>
                <div class="penta-side-box">
                    <b style="color:#dc2626;">🔴 紅盤 (由小到大)</b><br><br>
                    ${formatListToHTML(redList)}
                </div>
            </div>
        `;
    }

    function calculatePentatonic() {
        let resultsArea = document.getElementById('pentaResultsArea');
        const html = computePentatonicHTML(
            document.getElementById('pentaHigh').value,
            document.getElementById('pentaSubHigh').value,
            document.getElementById('pentaSubLow').value,
            document.getElementById('pentaLow').value
        );

        if (!html) {
            resultsArea.style.display = 'none';
            return;
        }

        resultsArea.style.display = 'block';
        resultsArea.innerHTML = html;
    }

    function clearPentatonicInputs() {
        document.getElementById('pentaHigh').value = '';
        document.getElementById('pentaSubHigh').value = '';
        document.getElementById('pentaSubLow').value = '';
        document.getElementById('pentaLow').value = '';
        document.getElementById('pentaResultsArea').style.display = 'none';
    }

    function openPentatonicWindowFromStats() {
        closeMultiSelectModal();
        const bar = document.getElementById('winPentaIndicatorBar');
        if (lastCalculatedRatio11 !== null && !isNaN(lastCalculatedRatio11)) {
            const fR11 = formatValue(lastCalculatedRatio11);
            bar.innerHTML = `1:1 指標：<span class="copyable-result" style="color:#0d9488; text-decoration:underline;" onclick="copyTextDirectly('${fR11}')">${fR11}</span>`;
        } else {
            bar.innerText = "1:1 指標：---";
        }
        calculatePentatonicWindow();
        document.getElementById('pentatonicWindowModal').style.display = 'flex';
    }

    function calculatePentatonicWindow() {
        const resArea = document.getElementById('winPentaResultsArea');
        const html = computePentatonicHTML(
            document.getElementById('winPentaHigh').value,
            document.getElementById('winPentaSubHigh').value,
            document.getElementById('winPentaSubLow').value,
            document.getElementById('winPentaLow').value
        );

        if (!html) {
            resArea.innerHTML = '<span style="color:#64748b;">請輸入或貼上至少兩個數字以即時運算五線譜...</span>';
            return;
        }
        resArea.innerHTML = html;
    }

    function clearPentatonicWindow() {
        document.getElementById('winPentaHigh').value = '';
        document.getElementById('winPentaSubHigh').value = '';
        document.getElementById('winPentaSubLow').value = '';
        document.getElementById('winPentaLow').value = '';
        calculatePentatonicWindow();
    }

    function returnToMultiSelectStats() {
        document.getElementById('pentatonicWindowModal').style.display = 'none';
        document.getElementById('multiSelectStatsModal').style.display = 'flex';
    }

    function closePentatonicWindow() {
        document.getElementById('pentatonicWindowModal').style.display = 'none';
    }

    function calculateData() {
        const calcBtn = document.getElementById('startCalcAllBtn');
        const originalBtnText = calcBtn ? calcBtn.innerText : '開始計算全部 (三組盤勢)';
        if (calcBtn) {
            calcBtn.innerText = '計算中...';
            calcBtn.disabled = true;
        }
        showToast("計算中...");

        setTimeout(() => {
            try {
                runCalculationCore(3);
            } finally {
                if (calcBtn) {
                    calcBtn.innerText = originalBtnText;
                    calcBtn.disabled = false;
                }
            }
        }, 0);
    }

    function runCalculationCore(targetResultTab = 3) {
        globalRawData = [];
        let hasData = false;

        let groupCounters = [0, 0, 0];
        let seasonTag = (currentMarket === 'winter') ? "冬" : "夏";
        let openAnchor = getSessionOpenTime();

        let sortedIndices = Array.from(builtRowIndices).sort((a, b) => a - b);

        for (let i of sortedIndices) {
            let timeBtn = document.getElementById(`time-btn-${i}`);
            let hInput = document.querySelector(`.high-${i}`);
            let lInput = document.querySelector(`.low-${i}`);
            let cInput = document.querySelector(`.close-${i}`);
            if (!timeBtn || !hInput || !lInput || !cInput) continue;

            let timeBtnText = timeBtn.innerText;
            let h = parseFloat(hInput.value);
            let l = parseFloat(lInput.value);
            let c = parseFloat(cInput.value);

            if (!isNaN(h) && !isNaN(l) && !isNaN(c)) {
                hasData = true;
                let cleanTime = timeBtnText.includes('\n') ? timeBtnText.split('\n')[0] : timeBtnText;
                if (cleanTime === "時間") cleanTime = `#${i}`;

                let tabIndex = getTabIndexFromRow(i); // 0=昨盤, 1=今盤, 2=全盤
                let rawGroupLabel = "";
                let colorStyle = { bg: "#e2e8f0", color: "#334155", border: "#cbd5e1" };
                let displayTime = "";

                if (tabIndex === 2) {
                    let monthPart = currentSelectedMonth;
                    let dayPart = "";

                    if (timeBtnText.includes('\n')) {
                        let parts = timeBtnText.split('\n');
                        monthPart = parts[0];
                        dayPart = parts[1];
                    } else if (timeBtnText !== "時間" && !timeBtnText.startsWith('#')) {
                        dayPart = timeBtnText;
                    }

                    if (monthColorMap[monthPart]) {
                        colorStyle = monthColorMap[monthPart];
                    }
                    rawGroupLabel = monthPart;

                    let prefixTag = `<span style="font-size:0.75em; background:${colorStyle.bg}; color:${colorStyle.color}; padding:1px 4px; border-radius:3px; font-weight:bold; border:1px solid ${colorStyle.border}; display:inline-block; margin-bottom:1px;">${rawGroupLabel}</span><br>`;
                    displayTime = `${prefixTag}${dayPart ? dayPart : '#' + i}`;
                } else {
                    if (cleanTime === openAnchor || groupCounters[tabIndex] === 0) {
                        groupCounters[tabIndex]++;
                    }
                    let currentGroupNum = groupCounters[tabIndex];

                    colorStyle = cycleColorStyles[(currentGroupNum - 1) % cycleColorStyles.length];
                    let groupSym = circledNums[currentGroupNum - 1] || `(${currentGroupNum})`;

                    let tabPrefixMap = ["昨", "今", "全"];
                    rawGroupLabel = `${tabPrefixMap[tabIndex]}${groupSym}${seasonTag}15K`;

                    let prefixTag = `<span style="font-size:0.75em; background:${colorStyle.bg}; color:${colorStyle.color}; padding:1px 4px; border-radius:3px; font-weight:bold; border:1px solid ${colorStyle.border}; display:inline-block; margin-bottom:1px;">${rawGroupLabel}</span><br>`;
                    displayTime = `${prefixTag}${cleanTime}`;
                }

                let mid = (h + l) / 2;
                let isHighBias = c >= mid;

                let entry, neutral, exhausted, ratio11, hiddenRev;

                neutral = round2(((c * 2 - l) + (c * 2 - h)) / 2);

                if (isHighBias) {
                    entry = round2(c * 2 - h);
                    exhausted = round2(c * 2 - l);
                    ratio11 = round2(h * 2 - l);
                    hiddenRev = round2(l * 2 - h);
                } else {
                    entry = round2(c * 2 - l);
                    exhausted = round2(c * 2 - h);
                    ratio11 = round2(l * 2 - h);
                    hiddenRev = round2(h * 2 - l);
                }

                let diffForDisplay = round2(Math.abs(entry - exhausted));
                let colorType = (isHighBias) ? "red" : "green";

                globalRawData.push({
                    originalIndex: i,
                    time: displayTime,
                    rawTimeString: cleanTime,
                    groupLabel: rawGroupLabel,
                    entry, neutral, exhausted, ratio11, hiddenRev,
                    diff: diffForDisplay, colorType,
                    origHigh: h, origLow: l, origClose: c, isHighBias,
                    tabIndex: tabIndex
                });
            }
        }

        if (!hasData) {
            alert("請至少完整輸入一組數據！");
            return;
        }

        globalRawData.sort((a, b) => a.originalIndex - b.originalIndex);

        availableGroupsInResult = [];
        selectedGroupFilters.clear();
        globalRawData.forEach(item => {
            if (!availableGroupsInResult.includes(item.groupLabel)) {
                availableGroupsInResult.push(item.groupLabel);
            }
            selectedGroupFilters.add(item.groupLabel);
        });

        currentFilteredData = [...globalRawData];
        for (let key in sortStates) sortStates[key] = 0;

        currentResultTab = targetResultTab;
        updateResultTabButtons(targetResultTab);

        multiSelectedIndices.clear();

        renderTable(currentFilteredData);
        document.getElementById('inputPage').classList.remove('active');
        document.getElementById('resultPage').classList.add('active');
        if (targetResultTab !== 2) {
            window.scrollTo({ top: 0, behavior: 'instant' });
        }

        setTimeout(() => {
            saveDataToStorage();
        }, 50);
    }

    function filterDataByCurrentResultTab(dataArray) {
        return dataArray.filter(item => {
            if (currentResultTab === 1) return item.tabIndex === 0; // 昨盤
            if (currentResultTab === 2) return item.tabIndex === 1; // 今盤
            if (currentResultTab === 3) return item.tabIndex === 0 || item.tabIndex === 1 || item.tabIndex === 2; // 全部 15K
            if (currentResultTab === 4) return item.tabIndex === 2; // 月份K
            if (currentResultTab === 5) return item.tabIndex === 0 || item.tabIndex === 1; // 昨今 15K
            return true;
        });
    }

    function renderTable(dataArray) {
        syncTodayLiveEntrySection();
        let tabFilteredData = filterDataByCurrentResultTab(dataArray);

        let pageRatio11MapCount = {};
        tabFilteredData.forEach(item => {
            let r11Formatted = formatValue(item.ratio11);
            let key = r11Formatted + "_" + item.colorType;
            pageRatio11MapCount[key] = (pageRatio11MapCount[key] || 0) + 1;
        });

        let pageHiddenRevMap = {};
        tabFilteredData.forEach(item => {
            let revValFormatted = formatValue(item.hiddenRev);
            let key = revValFormatted + "_" + item.colorType;
            pageHiddenRevMap[key] = (pageHiddenRevMap[key] || 0) + 1;
        });

        let tabNamesText = ["昨盤 15K", "今盤 15K", "全部 15K (昨+今+全)", "月份K", "昨今 15K"];
        let tabNameText = tabNamesText[currentResultTab - 1] || "計算結果";
        document.getElementById('resultTitle').innerText = `${tabNameText} 計算結果`;

        let getSortArrow = (field) => {
            if (sortStates[field] === 1) return " 🔽";
            if (sortStates[field] === 2) return " 🔼";
            return "";
        };

        let html = `<div class="table-wrapper"><table>
            <tr>
                <th class="col-time">時間</th>
                <th class="col-data" onclick="sortByColumn('entry')">進場${getSortArrow('entry')}</th>
                <th class="col-data" onclick="sortByColumn('neutral')">中性${getSortArrow('neutral')}</th>
                <th class="col-data" onclick="sortByColumn('exhausted')">力竭${getSortArrow('exhausted')}</th>
                <th class="col-data" onclick="sortByColumn('ratio11')">1:1${getSortArrow('ratio11')}</th>
                <th class="col-hidden-rev" onclick="sortByColumn('hiddenRev')">隱逆${getSortArrow('hiddenRev')}</th>
                <th class="col-diff">差距</th>
            </tr>`;

        let sequenceHighlightSet = new Set();
        for (let i = 0; i < tabFilteredData.length - 1; i++) {
            let currItem = tabFilteredData[i];
            let nextItem = tabFilteredData[i + 1];

            let currRatioVal = round2(currItem.ratio11);
            let nextExhaustedVal = round2(nextItem.exhausted);

            if (currItem.colorType === 'red' && nextExhaustedVal > currRatioVal) {
                sequenceHighlightSet.add(i);
            } else if (currItem.colorType === 'green' && nextExhaustedVal < currRatioVal) {
                sequenceHighlightSet.add(i);
            }
        }

        tabFilteredData.forEach((item, index) => {
            let entryVal = formatValue(item.entry);
            let neutralVal = formatValue(item.neutral);
            let exhaustedVal = formatValue(item.exhausted);
            let ratioVal = formatValue(item.ratio11);
            let diffVal = formatDiffValue(item.diff);
            let revVal = formatValue(item.hiddenRev);

            let r11Key = ratioVal + "_" + item.colorType;
            let ratioClass = (pageRatio11MapCount[r11Key] > 1) ? "duplicate-highlight" : "";

            if (sequenceHighlightSet.has(index)) {
                ratioClass += (ratioClass ? " " : "") + "sequence-compare-highlight";
            }

            let textColor = item.colorType === 'red' ? '#e74c3c' : '#27ae60';
            let dataIndex = globalRawData.indexOf(item);

            let exKey = exhaustedVal + "_" + item.colorType;
            let totalExMatches = pageRatio11MapCount[exKey] || 0;
            let isSameRowMatch = (ratioVal === exhaustedVal);
            let otherExMatches = isSameRowMatch ? totalExMatches - 1 : totalExMatches;
            let exhaustedClass = (otherExMatches > 0) ? "duplicate-highlight" : "";

            let revKey = revVal + "_" + item.colorType;
            let isRevDuplicateSameColor = (pageHiddenRevMap[revKey] && pageHiddenRevMap[revKey] > 1);

            let revDisplayColor = item.colorType === 'red' ? '#27ae60' : '#e74c3c';
            let revClass = isRevDuplicateSameColor ? "duplicate-highlight" : "";
            let hiddenRevText = `<span class="${revClass}" style="color: ${revDisplayColor}; font-weight: bold; display: inline-block; padding: 0 2px;">${revVal}</span>`;

            let isSelectedTimeCell = multiSelectedIndices.has(index);
            let timeCellClass = isSelectedTimeCell ? "col-time multi-selected" : "col-time";
            let rowClass = "result-row";
            if (currentResultTab === 3 || currentResultTab === 5) {
                if (item.tabIndex === 1) rowClass += " today-session-highlight";
                else if (item.tabIndex === 2) rowClass += " fullday-session-highlight";
            }

            html += `<tr class="${rowClass}">
                <td class="${timeCellClass}" 
                    onclick="handleTimeClick(${index}, event)">${item.time}</td>
                <td class="col-data" style="color: ${textColor};" onclick="copyValueToClipboard('${entryVal}', event)">${entryVal}</td>
                <td class="col-data" style="color: ${textColor};" onclick="copyValueToClipboard('${neutralVal}', event)">${neutralVal}</td>
                <td class="col-data ${exhaustedClass}" style="color: ${textColor};" onclick="copyValueToClipboard('${exhaustedVal}', event)">${exhaustedVal}</td>
                <td class="col-data ${ratioClass}" style="color: ${textColor};" onclick="copyValueToClipboard('${ratioVal}', event)">${ratioVal}</td>
                <td class="col-hidden-rev" onclick="copyValueToClipboard('${revVal}', event)">${hiddenRevText}</td>
                <td class="col-diff" onclick="openCalcModal(${dataIndex})">${diffVal}</td>
            </tr>`;
        });

        html += `</table></div>`;
        document.getElementById('resultContainer').innerHTML = html;
    }

    function handleTimeClick(index, event) {
        if (multiSelectedIndices.has(index)) {
            multiSelectedIndices.delete(index);
        } else {
            multiSelectedIndices.add(index);
        }
        renderTable(currentFilteredData);
    }

    function recordLastSearchedValue() {
        let inputEl = document.getElementById('closestSearchInput');
        if (!inputEl) return;
        let val = parseFloat(inputEl.value.trim());
        if (!isNaN(val)) {
            lastSearchedNumericValue = round2(val);
        }
    }

    function executeMultiSelectCalc() {
        if (multiSelectedIndices.size === 0) {
            alert("請先在時間列選取至少一筆資料！");
            return;
        }

        let tabFilteredData = filterDataByCurrentResultTab(currentFilteredData);

        let selectedItems = [];
        multiSelectedIndices.forEach(idx => {
            if (tabFilteredData[idx]) {
                selectedItems.push(tabFilteredData[idx]);
            }
        });

        if (selectedItems.length === 0) return;

        let todayExhaustedMap = new Map();
        let todayRatio11Map = new Map();
        globalRawData.forEach(item => {
            if (item.tabIndex === 1) {
                let exV = formatValue(item.exhausted);
                let r11V = formatValue(item.ratio11);
                let tLabel = item.rawTimeString || `#${item.originalIndex - yesterdayMaxGroups}`;
                if (!todayExhaustedMap.has(exV)) todayExhaustedMap.set(exV, []);
                todayExhaustedMap.get(exV).push(tLabel);
                if (!todayRatio11Map.has(r11V)) todayRatio11Map.set(r11V, []);
                todayRatio11Map.get(r11V).push(tLabel);
            }
        });

        let getTodayStarBadge = (numVal) => {
            let key = formatValue(numVal);
            let exTimes = todayExhaustedMap.get(key) || [];
            let r11Times = todayRatio11Map.get(key) || [];
            if (exTimes.length === 0 && r11Times.length === 0) return "";
            let tags = [];
            if (exTimes.length > 0) tags.push(`今盤力竭(${exTimes.join(',')})`);
            if (r11Times.length > 0) tags.push(`今盤1:1(${r11Times.join(',')})`);
            return `<span class="today-star-badge">🌟 ${tags.join('、')}</span>`;
        };

        // 僅針對所選K棒的「進場」欄位挑出最大值（進場（大））與最小值（進場（小）），兩者中點為「進場」
        let entryValues = selectedItems.map(item => item.entry);
        let entryBigVal = round2(Math.max(...entryValues));
        let entrySmallVal = round2(Math.min(...entryValues));
        let avgEntry = round2((entryBigVal + entrySmallVal) / 2);

        let ratioValues = selectedItems.map(item => item.ratio11);
        let avgRatio11High = round2(Math.max(...ratioValues));
        let avgRatio11Low = round2(Math.min(...ratioValues));
        let avgRatio11 = round2((avgRatio11High + avgRatio11Low) / 2);
        lastCalculatedRatio11 = avgRatio11;

        let neutralValues = selectedItems.map(item => item.neutral);
        let avgNeutralHigh = round2(Math.max(...neutralValues));
        let avgNeutralLow = round2(Math.min(...neutralValues));
        let avgNeutral = round2((avgNeutralHigh + avgNeutralLow) / 2);

        let exhaustedValues = selectedItems.map(item => item.exhausted);
        let avgExhaustedHigh = round2(Math.max(...exhaustedValues));
        let avgExhaustedLow = round2(Math.min(...exhaustedValues));
        let avgExhausted = round2((avgExhaustedHigh + avgExhaustedLow) / 2);

        let searchInputEl = document.getElementById('closestSearchInput');
        let currentSearchParsed = searchInputEl ? parseFloat(searchInputEl.value.trim()) : NaN;
        let baseRefVal = !isNaN(currentSearchParsed)
            ? round2(currentSearchParsed)
            : (lastSearchedNumericValue !== null && !isNaN(lastSearchedNumericValue) ? lastSearchedNumericValue : avgEntry);

        let isUpward = avgRatio11 >= avgEntry;
        let extremeLabel = isUpward ? "最低點" : "最高點";
        let fBaseRefVal = formatValue(baseRefVal);
        let extremeDisplayHTML = `<span class="copyable-result" style="color:#ea580c; font-weight:bold;" onclick="copyTextDirectly('${fBaseRefVal}')">${fBaseRefVal}</span>`;

        let entry1 = isUpward
            ? round2((baseRefVal + avgNeutralLow) / 2)
            : round2((baseRefVal + avgNeutralHigh) / 2);
        let entry2 = round2((baseRefVal + avgNeutral) / 2);

        let b1 = round2(Math.abs(entry1 - avgExhausted));
        let b2 = round2(Math.abs(entry1 - avgRatio11));
        let fEntry1 = formatValue(entry1), fB1 = formatDiffValue(b1), fB2 = formatDiffValue(b2);
        let entry1HTML = `<span class="copyable-result" onclick="copyTextDirectly('${fEntry1}')">${fEntry1}</span>（<span class="copyable-result" onclick="copyTextDirectly('${fB1}')">${fB1}</span>）（<span class="copyable-result" onclick="copyTextDirectly('${fB2}')">${fB2}</span>）`;

        let b3 = round2(Math.abs(entry2 - avgExhausted));
        let b4 = round2(Math.abs(entry2 - avgRatio11));
        let fEntry2 = formatValue(entry2), fB3 = formatDiffValue(b3), fB4 = formatDiffValue(b4);
        let entry2HTML = `<span class="copyable-result" onclick="copyTextDirectly('${fEntry2}')">${fEntry2}</span>（<span class="copyable-result" onclick="copyTextDirectly('${fB3}')">${fB3}</span>）（<span class="copyable-result" onclick="copyTextDirectly('${fB4}')">${fB4}</span>）`;

        let avgDefense = round2((avgNeutral + avgExhausted) / 2);

        let valEntry = round2(Math.abs(avgEntry - avgNeutral) / 2);
        let valNeutralExhausted = round2(Math.abs(avgNeutral - avgExhausted));
        let valNeutralRatio11 = round2(Math.abs(avgNeutral - avgRatio11));
        let val5 = round2(Math.abs(avgNeutralLow - avgRatio11));
        let val6 = round2(Math.abs(avgNeutralHigh - avgRatio11));
        let valDefenseExhausted = round2(Math.abs(avgDefense - avgExhausted));
        let valDefenseRatio11 = round2(Math.abs(avgDefense - avgRatio11));
        let valExhaustedLowRatio11 = round2(Math.abs(avgExhaustedLow - avgRatio11));
        let valExhaustedRatio11 = round2(Math.abs(avgExhausted - avgRatio11));
        let valExhaustedHighRatio11 = round2(Math.abs(avgExhaustedHigh - avgRatio11));
        let valEntrySmallRatio11 = round2(Math.abs(entrySmallVal - avgRatio11));
        let valEntryBigRatio11 = round2(Math.abs(entryBigVal - avgRatio11));

        const neutralStyle = "color:#0f172a; background:#dbeafe; border-left:4px solid #1d4ed8; padding:1px 6px; border-radius:4px; font-weight:bold; display:inline-block; margin:1px 0;";
        const exhaustedStyle = "color:#0f172a; background:#fae8ff; border-left:4px solid #a21caf; padding:1px 6px; border-radius:4px; font-weight:bold; display:inline-block; margin:1px 0;";
        const ratio11Style = "color:#0f172a; background:#ccfbf1; border-left:4px solid #0d9488; padding:1px 6px; border-radius:4px; font-weight:bold; display:inline-block; margin:1px 0;";
        const entryBoundStyle = "color:#0f172a; background:#ffedd5; border-left:4px solid #ea580c; padding:1px 6px; border-radius:4px; font-weight:bold; display:inline-block; margin:1px 0;";

        let fAvgNeutralLow = formatValue(avgNeutralLow), fVal5 = formatDiffValue(val5);
        let fAvgNeutral = formatValue(avgNeutral), fValNE = formatDiffValue(valNeutralExhausted), fValNR = formatDiffValue(valNeutralRatio11);
        let fAvgNeutralHigh = formatValue(avgNeutralHigh), fVal6 = formatDiffValue(val6);

        let neutralSmallLine = `<span style="${neutralStyle}"><span style="color:#1d4ed8;">中性（小）：</span><span class="copyable-result" style="color:#1d4ed8;" onclick="copyTextDirectly('${fAvgNeutralLow}')">${fAvgNeutralLow}</span>（<span class="copyable-result" style="color:#1d4ed8;" onclick="copyTextDirectly('${fVal5}')">${fVal5}</span>）</span><br>`;
        let neutralMidLine = `<span style="${neutralStyle}"><span style="color:#1e3a8a;">中性：</span><span class="copyable-result" style="color:#1e3a8a; text-decoration:underline;" onclick="copyTextDirectly('${fAvgNeutral}')">${fAvgNeutral}</span>（<span class="copyable-result" style="color:#1e3a8a;" onclick="copyTextDirectly('${fValNE}')">${fValNE}</span>）（<span class="copyable-result" style="color:#1e3a8a;" onclick="copyTextDirectly('${fValNR}')">${fValNR}</span>）</span><br>`;
        let neutralBigLine = `<span style="${neutralStyle}"><span style="color:#1d4ed8;">中性（大）：</span><span class="copyable-result" style="color:#1d4ed8;" onclick="copyTextDirectly('${fAvgNeutralHigh}')">${fAvgNeutralHigh}</span>（<span class="copyable-result" style="color:#1d4ed8;" onclick="copyTextDirectly('${fVal6}')">${fVal6}</span>）</span><br>`;

        let neutralBlockHTML = isUpward
            ? (neutralSmallLine + neutralMidLine + neutralBigLine)
            : (neutralBigLine + neutralMidLine + neutralSmallLine);

        let fAvgExLow = formatValue(avgExhaustedLow), fValExLR = formatDiffValue(valExhaustedLowRatio11);
        let fAvgEx = formatValue(avgExhausted), fValExR = formatDiffValue(valExhaustedRatio11);
        let fAvgExHigh = formatValue(avgExhaustedHigh), fValExHR = formatDiffValue(valExhaustedHighRatio11);

        let exhaustedSmallLine = `<span style="${exhaustedStyle}"><span style="color:#a21caf;">力竭（小）：</span><span class="copyable-result" style="color:#a21caf;" onclick="copyTextDirectly('${fAvgExLow}')">${fAvgExLow}</span>（<span class="copyable-result" style="color:#a21caf;" onclick="copyTextDirectly('${fValExLR}')">${fValExLR}</span>）</span>${getTodayStarBadge(avgExhaustedLow)}<br>`;
        let exhaustedMidLine = `<span style="${exhaustedStyle}"><span style="color:#86198f;">力竭：</span><span class="copyable-result" style="color:#86198f; text-decoration:underline;" onclick="copyTextDirectly('${fAvgEx}')">${fAvgEx}</span>（<span class="copyable-result" style="color:#86198f;" onclick="copyTextDirectly('${fValExR}')">${fValExR}</span>）</span>${getTodayStarBadge(avgExhausted)}<br>`;
        let exhaustedBigLine = `<span style="${exhaustedStyle}"><span style="color:#a21caf;">力竭（大）：</span><span class="copyable-result" style="color:#a21caf;" onclick="copyTextDirectly('${fAvgExHigh}')">${fAvgExHigh}</span>（<span class="copyable-result" style="color:#a21caf;" onclick="copyTextDirectly('${fValExHR}')">${fValExHR}</span>）</span>${getTodayStarBadge(avgExhaustedHigh)}<br>`;

        let exhaustedBlockHTML = isUpward
            ? (exhaustedSmallLine + exhaustedMidLine + exhaustedBigLine)
            : (exhaustedBigLine + exhaustedMidLine + exhaustedSmallLine);

        let fAvgR11Low = formatValue(avgRatio11Low);
        let fAvgR11 = formatValue(avgRatio11);
        let fAvgR11High = formatValue(avgRatio11High);

        let ratioSmallLine = `<span style="${ratio11Style}"><span style="color:#0f766e;">1:1指標（小）：</span><span class="copyable-result" style="color:#0f766e;" onclick="copyTextDirectly('${fAvgR11Low}')">${fAvgR11Low}</span></span>${getTodayStarBadge(avgRatio11Low)}<br>`;
        let ratioMidLine = `<span style="${ratio11Style}"><span style="color:#0d9488;">1:1指標：</span><span class="copyable-result" style="color:#0d9488; text-decoration:underline;" onclick="copyTextDirectly('${fAvgR11}')">${fAvgR11}</span></span>${getTodayStarBadge(avgRatio11)}<br>`;
        let ratioBigLine = `<span style="${ratio11Style}"><span style="color:#0f766e;">1:1指標（大）：</span><span class="copyable-result" style="color:#0f766e;" onclick="copyTextDirectly('${fAvgR11High}')">${fAvgR11High}</span></span>${getTodayStarBadge(avgRatio11High)}<br>`;

        let ratioBlockHTML = isUpward
            ? (ratioSmallLine + ratioMidLine + ratioBigLine)
            : (ratioBigLine + ratioMidLine + ratioSmallLine);

        let fEntrySmall = formatValue(entrySmallVal), fValESR = formatDiffValue(valEntrySmallRatio11);
        let fEntryBig = formatValue(entryBigVal), fValEBR = formatDiffValue(valEntryBigRatio11);

        let entrySmallLine = `<span style="${entryBoundStyle}"><span style="color:#c2410c;">進場（小）：</span><span class="copyable-result" style="color:#c2410c;" onclick="copyTextDirectly('${fEntrySmall}')">${fEntrySmall}</span>（<span class="copyable-result" style="color:#c2410c;" onclick="copyTextDirectly('${fValESR}')">${fValESR}</span>）</span><br>`;
        let entryBigLine = `<span style="${entryBoundStyle}"><span style="color:#c2410c;">進場（大）：</span><span class="copyable-result" style="color:#c2410c;" onclick="copyTextDirectly('${fEntryBig}')">${fEntryBig}</span>（<span class="copyable-result" style="color:#c2410c;" onclick="copyTextDirectly('${fValEBR}')">${fValEBR}</span>）</span><br>`;
        let entryBoundBlockHTML = isUpward
            ? (entrySmallLine + entryBigLine)
            : (entryBigLine + entrySmallLine);

        let fAvgEntry = formatValue(avgEntry), fValEntry = formatDiffValue(valEntry);
        let fAvgDef = formatValue(avgDefense), fValDE = formatDiffValue(valDefenseExhausted), fValDR = formatDiffValue(valDefenseRatio11);

        let resultHTML = `
<span style="color:#ea580c; font-weight:bold;">進場：</span><span class="copyable-result" style="color:#ea580c; font-weight:bold;" onclick="copyTextDirectly('${fAvgEntry}')">${fAvgEntry}</span>（<span class="copyable-result" style="color:#ea580c; font-weight:bold;" onclick="copyTextDirectly('${fValEntry}')">${fValEntry}</span>） <span style="color:#ea580c; font-weight:bold;">${extremeLabel}：</span>${extremeDisplayHTML}<br>
進場⑴：${entry1HTML}<br>
進場⑵：${entry2HTML}<br>
${neutralBlockHTML}防守：<span class="copyable-result" onclick="copyTextDirectly('${fAvgDef}')">${fAvgDef}</span>（<span class="copyable-result" onclick="copyTextDirectly('${fValDE}')">${fValDE}</span>）（<span class="copyable-result" onclick="copyTextDirectly('${fValDR}')">${fValDR}</span>）<br>
${exhaustedBlockHTML}${ratioBlockHTML}${entryBoundBlockHTML}
        `;

        document.getElementById('multiSelectStatsBox').innerHTML = resultHTML;
        document.getElementById('multiSelectStatsModal').style.display = 'flex';
    }

    function copyTextDirectly(val) {
        navigator.clipboard.writeText(val.toString()).then(() => {
            showToast(`已複製: ${val}`);
        }).catch(err => {
            showToast("複製失敗");
        });
    }

    document.addEventListener('contextmenu', function(e) {
        if (e.target.classList.contains('copyable-result')) {
            e.preventDefault();
            copyTextDirectly(e.target.innerText.trim());
        }
    });

    function closeMultiSelectModal() {
        document.getElementById('multiSelectStatsModal').style.display = 'none';
    }

    function copyValueToClipboard(val, event) {
        event.stopPropagation();
        if (val === "" || val === undefined || isNaN(parseFloat(val))) return;
        navigator.clipboard.writeText(val.toString()).then(() => {
            showToast(`已複製: ${val}`);
        }).catch(err => {
            showToast("複製失敗");
        });
    }

    function showToast(message) {
        let toast = document.getElementById("toast");
        toast.innerText = message;
        toast.className = "show";
        setTimeout(() => { toast.className = toast.className.replace("show", ""); }, 1500);
    }

    function sortByColumn(field) {
        let currentState = sortStates[field];
        for (let key in sortStates) sortStates[key] = 0;

        if (currentState === 0) {
            sortStates[field] = 1;
            if(field === 'hiddenRev') {
                currentFilteredData.sort((a, b) => b.hiddenRev - a.hiddenRev);
            } else {
                currentFilteredData.sort((a, b) => b[field] - a[field]);
            }
        } else if (currentState === 1) {
            sortStates[field] = 2;
            if(field === 'hiddenRev') {
                currentFilteredData.sort((a, b) => a.hiddenRev - b.hiddenRev);
            } else {
                currentFilteredData.sort((a, b) => a[field] - b[field]);
            }
        } else {
            sortStates[field] = 0;
            currentFilteredData.sort((a, b) => a.originalIndex - b.originalIndex);
        }
        renderTable(currentFilteredData);
    }

    function filterData(type) {
        for (let key in sortStates) sortStates[key] = 0;
        let baseData = globalRawData.filter(item => selectedGroupFilters.has(item.groupLabel));

        if (type === 'red') {
            currentFilteredData = baseData.filter(item => item.colorType === 'red');
        } else if (type === 'green') {
            currentFilteredData = baseData.filter(item => item.colorType === 'green');
        } else {
            currentFilteredData = [...baseData];
            currentFilteredData.sort((a, b) => a.originalIndex - b.originalIndex);
        }
        renderTable(currentFilteredData);
    }

    function isGroupInCurrentResultTab(groupLabel) {
        if (currentResultTab === 1) return groupLabel.startsWith('昨');
        if (currentResultTab === 2) return groupLabel.startsWith('今');
        if (currentResultTab === 4) return groupLabel.includes('月');
        if (currentResultTab === 5) return groupLabel.startsWith('昨') || groupLabel.startsWith('今');
        return true;
    }

    function openTimeFilterModal() {
        const grid = document.getElementById('timeFilterGrid');
        const modalHeader = document.getElementById('timeFilterModalHeader');
        const actionBtns = document.getElementById('timeFilterActions');
        grid.innerHTML = '';

        modalHeader.innerText = "選擇要顯示的 15K 群組 / 月份";
        actionBtns.style.display = "flex";

        let allFullBtn = document.createElement('div');
        let currentTabGroups = availableGroupsInResult.filter(g => isGroupInCurrentResultTab(g));
        let allSelected = currentTabGroups.every(g => selectedGroupFilters.has(g));
        allFullBtn.className = allSelected ? 'time-option selected-filter' : 'time-option';
        allFullBtn.style.gridColumn = "span 3";
        allFullBtn.style.backgroundColor = "#0284c7";
        allFullBtn.style.color = "white";
        allFullBtn.innerHTML = `🌐 全選 / 全部顯示 (全部群組)`;
        allFullBtn.onclick = () => {
            let currentlyAllSelected = currentTabGroups.every(g => selectedGroupFilters.has(g));
            selectAllTimeFilters(!currentlyAllSelected);
            openTimeFilterModal();
        };
        grid.appendChild(allFullBtn);

        availableGroupsInResult.forEach(groupLabel => {
            if (!isGroupInCurrentResultTab(groupLabel)) return;

            let btn = document.createElement('div');
            btn.className = selectedGroupFilters.has(groupLabel) ? 'time-option selected-filter' : 'time-option';
            btn.innerText = groupLabel.includes('月') ? `${groupLabel}` : `15K 群組\n${groupLabel}`;
            btn.onclick = () => {
                if (selectedGroupFilters.has(groupLabel)) {
                    selectedGroupFilters.delete(groupLabel);
                    btn.className = 'time-option';
                } else {
                    selectedGroupFilters.add(groupLabel);
                    btn.className = 'time-option selected-filter';
                }
            };
            grid.appendChild(btn);
        });

        document.getElementById('timeFilterModal').style.display = 'flex';
    }

    function selectAllTimeFilters(status) {
        let currentTabGroups = availableGroupsInResult.filter(g => isGroupInCurrentResultTab(g));

        currentTabGroups.forEach((groupLabel) => {
            if (status) {
                selectedGroupFilters.add(groupLabel);
            } else {
                selectedGroupFilters.delete(groupLabel);
            }
        });
    }

    function applyTimeFilter() {
        document.getElementById('timeFilterModal').style.display = 'none';
        filterData('all');
    }

    function scrollToTop() {
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function scrollToBottom() {
        window.scrollTo({ top: document.documentElement.scrollHeight, behavior: 'smooth' });
    }

    function handleSearchKeydown(event) {
        if (event.key === 'Enter') {
            event.preventDefault();
            searchClosestValueInSortedColumn();
        }
    }

    function searchClosestValueInSortedColumn() {
        if (multiSelectedIndices.size > 0) {
            multiSelectedIndices.clear();
            document.querySelectorAll('#resultContainer td.col-time.multi-selected').forEach(el => {
                el.classList.remove('multi-selected');
            });
        }

        let inputValStr = document.getElementById('closestSearchInput').value.trim();
        let inputVal = parseFloat(inputValStr);
        document.querySelectorAll('.closest-search-highlight').forEach(el => el.classList.remove('closest-search-highlight'));

        if (isNaN(inputVal)) {
            showToast("請先輸入有效的數字");
            return;
        }

        lastSearchedNumericValue = round2(inputVal);

        let sortedField = null;
        for (let key in sortStates) {
            if (sortStates[key] > 0) {
                sortedField = key;
                break;
            }
        }

        let fieldMap = { entry: 1, neutral: 2, exhausted: 3, ratio11: 4, hiddenRev: 5 };
        let targetCellIndices = sortedField ? [fieldMap[sortedField]] : [1, 2, 3, 4, 5];

        let tableRows = document.querySelectorAll('#resultContainer .result-row');
        if (tableRows.length === 0) return;

        let targetRoundedVal = round2(inputVal);
        let exactCell = null;
        let exactRow = null;

        for (let i = 0; i < tableRows.length; i++) {
            let cells = tableRows[i].querySelectorAll('td');
            for (let j = 0; j < targetCellIndices.length; j++) {
                let cellIdx = targetCellIndices[j];
                if (cells[cellIdx]) {
                    let cellNum = round2(parseFloat(cells[cellIdx].innerText.trim()));
                    if (!isNaN(cellNum) && cellNum === targetRoundedVal) {
                        exactCell = cells[cellIdx];
                        exactRow = tableRows[i];
                        break;
                    }
                }
            }
            if (exactCell) break;
        }

        if (exactCell && exactRow) {
            exactRow.scrollIntoView({ behavior: 'smooth', block: 'center' });
            exactCell.classList.add('closest-search-highlight');
            showToast(`找到完全相符數值: ${formatValue(targetRoundedVal)}`);
            return;
        }

        let closestDiff = Infinity;
        let closestCell = null;
        let closestRow = null;
        let closestValStr = null;

        for (let i = 0; i < tableRows.length; i++) {
            let cells = tableRows[i].querySelectorAll('td');
            for (let j = 0; j < targetCellIndices.length; j++) {
                let cellIdx = targetCellIndices[j];
                if (cells[cellIdx]) {
                    let rawCellText = cells[cellIdx].innerText.trim();
                    let cellNum = parseFloat(rawCellText);
                    if (!isNaN(cellNum)) {
                        let diff = Math.abs(cellNum - inputVal);
                        if (diff < closestDiff) {
                            closestDiff = diff;
                            closestCell = cells[cellIdx];
                            closestRow = tableRows[i];
                            closestValStr = rawCellText;
                        }
                    }
                }
            }
        }

        if (closestCell && closestRow) {
            closestRow.scrollIntoView({ behavior: 'smooth', block: 'center' });
            closestCell.classList.add('closest-search-highlight');
            showToast(`無完全相符，找到最接近數值: ${closestValStr} (差 ${formatDiffValue(closestDiff)})`);
        }
    }

    function openCalcModal(index) {
        selectedItemForCalc = globalRawData[index];
        const modal = document.getElementById('calcModal');

        document.getElementById('calcModalTitle').innerText = `差距詳細計算 (編號 #${selectedItemForCalc.originalIndex})`;

        const isRed = selectedItemForCalc.colorType === 'red';
        const ratioVal = formatValue(selectedItemForCalc.ratio11);
        const hiddenRevVal = formatValue(selectedItemForCalc.hiddenRev);

        document.getElementById('calcResultBox').innerHTML = `
            <div style="margin-bottom:15px; padding:12px; background:#f0f9ff; border-radius:8px; border:1px solid #bae6fd;">
                <b>1:1 數值：${ratioVal} (${isRed ? '<span style="color:red;">紅色 (高點計算) - 請輸入低點</span>' : '<span style="color:green;">綠色 (低點計算) - 請輸入高點</span>'})</b><br><br>
                高：<b>${formatValue(selectedItemForCalc.origHigh)}</b>、低：<b>${formatValue(selectedItemForCalc.origLow)}</b>、收：<b>${formatValue(selectedItemForCalc.origClose)}</b>、隱逆：<b>${hiddenRevVal}</b><br><br>
                請輸入對應的<b>${isRed ? '低點' : '高點'}</b>數值：
                <div style="display:flex; gap:8px; margin-top:8px; align-items:center; justify-content:center;">
                    <input type="text" inputmode="decimal" id="calcInputA" placeholder="${isRed ? '輸入低點' : '輸入高點'}" style="width:140px; padding:10px 4px; border:2px solid #ccc; border-radius:6px; text-align:center; font-size:1.2em; font-weight:bold;">
                    <button onclick="performAdvancedCalc(${isRed ? 1 : 0})" style="background:#0284c7; color:white; border:none; border-radius:8px; cursor:pointer; font-weight:bold; padding:10px 16px; font-size:1em;">計算</button>
                </div>
            </div>
            <div id="advancedCalcOutput"></div>
        `;
        modal.style.display = 'flex';
    }

    function performAdvancedCalc(isRedMode) {
        const inputVal = parseFloat(document.getElementById('calcInputA').value);
        if(isNaN(inputVal)) {
            alert("請先輸入有效的數字！");
            return;
        }

        const hiddenRevVal = formatValue(selectedItemForCalc.hiddenRev);

        if (!isRedMode) {
            const high = inputVal;
            const low = selectedItemForCalc.ratio11;

            const middle = (high + low) / 2;
            const midUp = (high + middle) / 2;
            const midDown = (middle + low) / 2;

            const r_highMid = (high * 2 + middle) / 3;
            const r_1 = (high * 2 + midUp) / 3;
            const r_2 = (midUp * 2 + middle) / 3;
            const r_3 = (middle * 2 + midDown) / 3;
            const r_4 = (midDown * 2 + low) / 3;

            let resultsList = [
                { name: "最高", val: high },
                { name: "高中層", val: r_highMid },
                { name: "第一層", val: r_1 },
                { name: "中上", val: midUp },
                { name: "第二層", val: r_2 },
                { name: "中線", val: middle },
                { name: "第三層", val: r_3 },
                { name: "中下", val: midDown },
                { name: "第四層", val: r_4 },
                { name: "最低", val: low }
            ];

            resultsList.sort((a, b) => b.val - a.val);

            let htmlOutput = `
                <div style="padding:12px; background:#f0fdf4; border-radius:6px; border-left:5px solid #10b981; margin-bottom: 12px;">
                    <b style="color:#047857;">📊 五線譜主計算結果：</b><br>
                    • 高：<span style="color:#dc2626;"><b>${formatValue(high)}</b></span><br>
                    • 低：<span style="color:#16a34a;"><b>${formatValue(low)}</b></span><br>
                    • 收：<b>${formatValue(selectedItemForCalc.origClose)}</b><br>
                    • 隱逆：<b>${hiddenRevVal}</b><br><br>
                    • 中上：<b>${formatValue(midUp)}</b><br>
                    • 中線：<span style="color:#2563eb;"><b>${formatValue(middle)}</b></span><br>
                    • 中下：<b>${formatValue(midDown)}</b><br>
                </div>
                <div style="padding:12px; background:#fdf4ff; border-radius:6px; border-left:5px solid #9333ea;">
                    <b style="color:#7e22ce;">📈 計算結果 (由大到小)：</b><br><br>
            `;

            resultsList.forEach(item => {
                let colorStyle = "";
                if (item.name === "最高") colorStyle = "color:#dc2626; font-weight:bold;";
                else if (item.name === "最低") colorStyle = "color:#16a34a; font-weight:bold;";
                else if (item.name === "中線") colorStyle = "color:#2563eb; font-weight:bold;";
                else if (item.name === "第一層") colorStyle = "color:#9333ea; font-weight:bold;";
                else colorStyle = "color:#334155;";

                htmlOutput += `• ${item.name}：<span style="${colorStyle}">${formatValue(item.val)}</span><br>`;
            });
            htmlOutput += `</div>`;

            document.getElementById('advancedCalcOutput').innerHTML = htmlOutput;

        } else {
            const high = selectedItemForCalc.ratio11;
            const low = inputVal;

            const middle = (high + low) / 2;
            const midUp = (high + middle) / 2;
            const midDown = (middle + low) / 2;

            const r_lowMid = (low * 2 + middle) / 3;
            const r_1 = (low * 2 + midDown) / 3;
            const r_2 = (midDown * 2 + middle) / 3;
            const r_3 = (middle * 2 + midUp) / 3;
            const r_4 = (midUp * 2 + high) / 3;

            let resultsList = [
                { name: "最低", val: low },
                { name: "低中層", val: r_lowMid },
                { name: "第一層", val: r_1 },
                { name: "中下", val: midDown },
                { name: "第二層", val: r_2 },
                { name: "中線", val: middle },
                { name: "第三層", val: r_3 },
                { name: "中上", val: midUp },
                { name: "第四層", val: r_4 },
                { name: "最高", val: high }
            ];

            resultsList.sort((a, b) => a.val - b.val);

            let htmlOutput = `
                <div style="padding:12px; background:#f0fdf4; border-radius:6px; border-left:5px solid #10b981; margin-bottom: 12px;">
                    <b style="color:#047857;">📊 五線譜主計算結果：</b><br>
                    • 高：<span style="color:#dc2626;"><b>${formatValue(high)}</b></span><br>
                    • 低：<span style="color:#16a34a;"><b>${formatValue(low)}</b></span><br>
                    • 收：<b>${formatValue(selectedItemForCalc.origClose)}</b><br>
                    • 隱逆：<b>${hiddenRevVal}</b><br><br>
                    • 中上：<b>${formatValue(midUp)}</b><br>
                    • 中線：<span style="color:#2563eb;"><b>${formatValue(middle)}</b></span><br>
                    • 中下：<b>${formatValue(midDown)}</b><br>
                </div>
                <div style="padding:12px; background:#fdf4ff; border-radius:6px; border-left:5px solid #9333ea;">
                    <b style="color:#7e22ce;">📈 計算結果 (由小到大)：</b><br><br>
            `;

            resultsList.forEach(item => {
                let colorStyle = "";
                if (item.name === "最高") colorStyle = "color:#dc2626; font-weight:bold;";
                else if (item.name === "最低") colorStyle = "color:#16a34a; font-weight:bold;";
                else if (item.name === "中線") colorStyle = "color:#2563eb; font-weight:bold;";
                else if (item.name === "第一層") colorStyle = "color:#9333ea; font-weight:bold;";
                else colorStyle = "color:#334155;";

                htmlOutput += `• ${item.name}：<span style="${colorStyle}">${formatValue(item.val)}</span><br>`;
            });
            htmlOutput += `</div>`;

            document.getElementById('advancedCalcOutput').innerHTML = htmlOutput;
        }
    }

    function closeCalcModal() {
        document.getElementById('calcModal').style.display = 'none';
        selectedItemForCalc = null;
    }

    function clearInputs() {
        let { startIdx, endIdx } = getTabRange(currentInputTab);
        let tabNames = ["昨盤", "今盤", "全盤"];
        let tabName = tabNames[currentInputTab - 1];

        if (confirm(`確定要清除「${tabName}」頁面 (第 ${startIdx} 至 ${endIdx} 筆) 的所有資料嗎？`)) {
            for (let i of Array.from(builtRowIndices)) {
                if (i >= startIdx && i <= endIdx) {
                    let tBtn = document.getElementById(`time-btn-${i}`);
                    let hInp = document.querySelector(`.high-${i}`);
                    let lInp = document.querySelector(`.low-${i}`);
                    let cInp = document.querySelector(`.close-${i}`);
                    if (tBtn) tBtn.innerText = "時間";
                    if (hInp) hInp.value = '';
                    if (lInp) lInp.value = '';
                    if (cInp) cInp.value = '';

                    let row = document.getElementById(`row-${i}`);
                    if (row) {
                        if (i < startIdx + 5) {
                            row.classList.add('visible');
                        } else {
                            row.classList.remove('visible');
                        }
                    }
                }
            }
            ensureRowsRangeExists(startIdx, startIdx + 4, 5);
            saveDataToStorage();
        }
    }

    function goBack() {
        document.getElementById('resultPage').classList.remove('active');
        document.getElementById('inputPage').classList.add('active');
    }

    window.onload = function() {
        ensureRowsRangeExists(1, 5, 5);
        loadDataFromStorage();
    };
</script>

</body>
</html>
