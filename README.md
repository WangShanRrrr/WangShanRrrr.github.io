<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="default">
    <meta name="apple-mobile-web-app-title" content="家庭点菜">
    <link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🍽️</text></svg>">
    <title>🏠 家庭点菜</title>
    <style>
        :root {
            --primary: #e8452d;
            --primary-dark: #c0392b;
            --primary-light: #fff0ed;
            --gold: #f5a623;
            --bg: #f8f6f3;
            --card-bg: #ffffff;
            --text: #2c2416;
            --text-secondary: #8b7e6a;
            --border: #e8e0d5;
            --shadow: 0 2px 12px rgba(0, 0, 0, 0.07);
            --shadow-lg: 0 8px 30px rgba(0, 0, 0, 0.12);
            --radius: 14px;
            --radius-sm: 10px;
            --radius-xs: 6px;
            --safe-bottom: env(safe-area-inset-bottom, 16px);
            --cart-height: 64px;
            --header-height: 52px;
            --category-height: 44px;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Segoe UI', sans-serif;
            background: var(--bg);
            color: var(--text);
            min-height: 100vh;
            min-height: 100dvh;
            -webkit-tap-highlight-color: transparent;
            -webkit-font-smoothing: antialiased;
            user-select: none;
            -webkit-user-select: none;
            overflow-x: hidden;
            padding-bottom: calc(var(--cart-height) + var(--safe-bottom) + 20px);
        }

        .header {
            position: sticky;
            top: 0;
            z-index: 100;
            background: var(--card-bg);
            padding: 8px 16px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            height: var(--header-height);
            box-shadow: 0 1px 3px rgba(0, 0, 0, 0.04);
            border-bottom: 1px solid var(--border);
        }
        .header .logo {
            display: flex;
            align-items: center;
            gap: 8px;
            font-weight: 700;
            font-size: 18px;
            color: var(--primary);
            letter-spacing: 0.5px;
        }
        .header .logo .icon { font-size: 26px; }
        .header-actions { display: flex; gap: 6px; }
        .btn-icon {
            width: 36px; height: 36px; border-radius: 50%;
            border: 1.5px solid var(--border); background: var(--card-bg);
            cursor: pointer; font-size: 18px; display: flex; align-items: center; justify-content: center;
            transition: all 0.2s; color: var(--text-secondary); position: relative;
        }
        .btn-icon:active { background: #f5f5f5; transform: scale(0.94); }

        .category-bar {
            position: sticky;
            top: var(--header-height);
            z-index: 99;
            background: var(--card-bg);
            padding: 8px 12px;
            display: flex;
            gap: 8px;
            overflow-x: auto;
            scrollbar-width: none;
            -ms-overflow-style: none;
            border-bottom: 1px solid var(--border);
            height: var(--category-height);
            align-items: center;
        }
        .category-bar::-webkit-scrollbar { display: none; }
        .category-tag {
            flex-shrink: 0;
            padding: 7px 16px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.25s;
            white-space: nowrap;
            border: 1.5px solid var(--border);
            background: #fff;
            color: var(--text-secondary);
        }
        .category-tag.active {
            background: var(--primary);
            color: #fff;
            border-color: var(--primary);
            font-weight: 600;
            box-shadow: 0 2px 8px rgba(232, 69, 45, 0.3);
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 12px;
            padding: 12px;
            max-width: 700px;
            margin: 0 auto;
        }
        @media (min-width: 500px) {
            .menu-grid { grid-template-columns: repeat(3, 1fr); gap: 14px; padding: 16px; }
        }
        @media (min-width: 768px) {
            .menu-grid { grid-template-columns: repeat(4, 1fr); gap: 16px; padding: 20px; }
        }
        .dish-card {
            background: var(--card-bg);
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            cursor: pointer;
            transition: all 0.25s;
            position: relative;
            border: 1.5px solid transparent;
            display: flex;
            flex-direction: column;
        }
        .dish-card:active { transform: scale(0.97); box-shadow: var(--shadow-lg); }
        .dish-card.highlight { border-color: var(--primary); animation: pulse-border 0.6s ease-out; }
        @keyframes pulse-border {
            0%, 100% { border-color: var(--primary); box-shadow: 0 0 0 0 rgba(232, 69, 45, 0.4); }
            50% { border-color: var(--primary); box-shadow: 0 0 0 10px rgba(232, 69, 45, 0); }
        }
        .dish-img-wrap { width: 100%; aspect-ratio: 4/3; overflow: hidden; position: relative; background: #f5f0eb; flex-shrink: 0; }
        .dish-img-wrap img { width: 100%; height: 100%; object-fit: cover; display: block; transition: transform 0.3s; }
        .dish-card:active .dish-img-wrap img { transform: scale(1.05); }
        .dish-img-placeholder {
            width: 100%; height: 100%; display: flex; align-items: center; justify-content: center;
            font-size: 52px; background: linear-gradient(135deg, #fdf6f0 0%, #fef0e8 50%, #fdf4ed 100%);
            position: relative;
        }
        .dish-img-placeholder::after {
            content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 40%;
            background: linear-gradient(to top, rgba(0, 0, 0, 0.03), transparent);
            border-radius: 0 0 60% 60%;
        }
        .dish-info { padding: 10px 12px 12px; flex: 1; display: flex; flex-direction: column; gap: 4px; }
        .dish-name {
            font-weight: 600; font-size: 14px; line-height: 1.3; display: -webkit-box;
            -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; color: var(--text);
        }
        .dish-desc {
            font-size: 11px; color: var(--text-secondary); display: -webkit-box;
            -webkit-line-clamp: 1; -webkit-box-orient: vertical; overflow: hidden; line-height: 1.4;
        }
        .dish-bottom { display: flex; align-items: center; justify-content: space-between; margin-top: auto; padding-top: 4px; }
        .dish-price { font-weight: 700; font-size: 17px; color: var(--primary); letter-spacing: -0.5px; }
        .dish-price .symbol { font-size: 12px; font-weight: 500; }
        .dish-add-btn {
            width: 32px; height: 32px; border-radius: 50%; background: var(--primary); color: #fff;
            border: none; font-size: 20px; cursor: pointer; display: flex; align-items: center; justify-content: center;
        }

        .empty-state { text-align: center; padding: 50px 20px; color: var(--text-secondary); }
        .empty-state .icon { font-size: 64px; display: block; margin-bottom: 12px; }

        .cart-bar {
            position: fixed; bottom: 0; left: 0; right: 0; z-index: 200; background: #1f1a15;
            padding: 10px 16px; padding-bottom: calc(10px + var(--safe-bottom));
            display: flex; align-items: center; justify-content: space-between;
            box-shadow: 0 -4px 20px rgba(0, 0, 0, 0.2); cursor: pointer; min-height: var(--cart-height);
        }
        .cart-bar-left { display: flex; align-items: center; gap: 10px; }
        .cart-icon-wrap {
            position: relative; width: 44px; height: 44px; background: var(--primary); border-radius: 50%;
            display: flex; align-items: center; justify-content: center; font-size: 22px;
        }
        .cart-count-badge {
            position: absolute; top: -6px; right: -6px; background: #ffc107; color: #1f1a15;
            font-size: 11px; font-weight: 700; min-width: 20px; height: 20px; border-radius: 10px;
            display: flex; align-items: center; justify-content: center; padding: 0 5px; line-height: 1;
        }
        .cart-total { color: #fff; font-weight: 700; font-size: 20px; }
        .cart-total .symbol { font-size: 13px; font-weight: 500; opacity: 0.8; }
        .cart-bar-right { display: flex; align-items: center; gap: 6px; color: #ccc; font-size: 13px; }
        .cart-bar-right .arrow { font-size: 16px; }

        .cart-overlay {
            position: fixed; inset: 0; background: rgba(0, 0, 0, 0.5); z-index: 300;
            opacity: 0; pointer-events: none; transition: opacity 0.3s;
        }
        .cart-overlay.open { opacity: 1; pointer-events: auto; }
        .cart-panel {
            position: fixed; bottom: 0; left: 0; right: 0; z-index: 301; background: #fff;
            border-radius: 20px 20px 0 0; max-height: 65vh; max-height: 65dvh;
            display: flex; flex-direction: column; transform: translateY(100%);
            transition: transform 0.35s cubic-bezier(0.32, 0.72, 0, 1); box-shadow: 0 -10px 40px rgba(0, 0, 0, 0.2);
            padding-bottom: var(--safe-bottom);
        }
        .cart-panel.open { transform: translateY(0); }
        .cart-panel-header { display: flex; align-items: center; justify-content: space-between; padding: 16px 20px; border-bottom: 1px solid var(--border); }
        .btn-clear { background: none; border: none; color: #999; font-size: 13px; cursor: pointer; padding: 6px 10px; border-radius: 14px; }
        .cart-panel-list { flex: 1; overflow-y: auto; padding: 8px 16px; -webkit-overflow-scrolling: touch; }
        .cart-item { display: flex; align-items: center; gap: 12px; padding: 12px 0; border-bottom: 1px solid #f5f5f5; }
        .cart-item-img { width: 52px; height: 52px; border-radius: var(--radius-xs); object-fit: cover; background: #f5f0eb; flex-shrink: 0; }
        .cart-item-img.placeholder { display: flex; align-items: center; justify-content: center; font-size: 28px; background: #fdf6f0; }
        .cart-item-info { flex: 1; min-width: 0; }
        .cart-item-name { font-weight: 600; font-size: 14px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .cart-item-price { font-size: 12px; color: var(--text-secondary); margin-top: 2px; }
        .cart-item-ctrl { display: flex; align-items: center; gap: 10px; flex-shrink: 0; }
        .cart-item-ctrl button {
            width: 30px; height: 30px; border-radius: 50%; border: 1.5px solid #ddd; background: #fff;
            cursor: pointer; font-size: 16px; font-weight: 600; display: flex; align-items: center; justify-content: center;
        }
        .cart-item-ctrl .qty { font-weight: 700; font-size: 15px; min-width: 22px; text-align: center; color: var(--primary); }
        .cart-panel-footer { padding: 14px 20px; border-top: 1px solid var(--border); display: flex; align-items: center; justify-content: space-between; background: #fafaf9; }
        .cart-panel-total { font-weight: 700; font-size: 20px; color: var(--primary); }
        .btn-submit {
            background: var(--primary); color: #fff; border: none; padding: 12px 28px; border-radius: 24px;
            font-size: 15px; font-weight: 600; cursor: pointer;
        }

        .toast {
            position: fixed; top: 80px; left: 50%; transform: translateX(-50%) translateY(-20px);
            background: #1f1a15; color: #fff; padding: 10px 22px; border-radius: 22px; font-size: 14px;
            font-weight: 500; z-index: 999; opacity: 0; pointer-events: none; transition: all 0.35s cubic-bezier(0.32, 0.72, 0, 1);
            white-space: nowrap;
        }
        .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

        .admin-overlay {
            position: fixed; inset: 0; background: rgba(0, 0, 0, 0.6); z-index: 400;
            opacity: 0; pointer-events: none; transition: opacity 0.3s;
        }
        .admin-overlay.open { opacity: 1; pointer-events: auto; }
        .admin-panel {
            position: fixed; top: 0; right: 0; bottom: 0; width: 100%; max-width: 450px; z-index: 401; background: #fff;
            display: flex; flex-direction: column; transform: translateX(100%);
            transition: transform 0.35s cubic-bezier(0.32, 0.72, 0, 1); box-shadow: -4px 0 30px rgba(0, 0, 0, 0.2);
        }
        .admin-panel.open { transform: translateX(0); }
        .admin-header { display: flex; align-items: center; justify-content: space-between; padding: 14px 18px; border-bottom: 1px solid var(--border); background: #fafaf9; }
        .admin-list { flex: 1; overflow-y: auto; padding: 10px 14px; -webkit-overflow-scrolling: touch; }
        .admin-dish-item { display: flex; align-items: center; gap: 12px; padding: 10px; border-radius: var(--radius-sm); margin-bottom: 8px; background: #fafaf9; border: 1px solid transparent; }
        .admin-dish-img { width: 56px; height: 56px; border-radius: var(--radius-xs); object-fit: cover; background: #f5f0eb; flex-shrink: 0; }
        .admin-dish-img.placeholder { display: flex; align-items: center; justify-content: center; font-size: 30px; background: #fdf6f0; }
        .admin-dish-info { flex: 1; min-width: 0; }
        .admin-dish-name { font-weight: 600; font-size: 14px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
        .admin-dish-meta { font-size: 11px; color: var(--text-secondary); margin-top: 2px; }
        .admin-dish-actions { display: flex; gap: 6px; flex-shrink: 0; }
        .btn-sm { padding: 7px 13px; border-radius: 16px; border: 1.5px solid #ddd; background: #fff; cursor: pointer; font-size: 12px; font-weight: 500; }
        .btn-sm.danger { border-color: #ffd4d4; color: #d44; }
        .admin-add-bar { padding: 12px 14px; border-top: 1px solid var(--border); display: flex; gap: 8px; background: #fafaf9; padding-bottom: calc(12px + var(--safe-bottom)); }
        .btn-add-dish { flex: 1; padding: 13px; border-radius: 24px; border: 2px dashed #d0c8bb; background: #fff; cursor: pointer; font-size: 15px; font-weight: 600; color: var(--text-secondary); }
        .btn-export { padding: 13px 16px; border-radius: 24px; border: 1.5px solid #d0c8bb; background: #fff; cursor: pointer; font-size: 13px; font-weight: 500; color: var(--text-secondary); }

        .form-overlay {
            position: fixed; inset: 0; background: rgba(0, 0, 0, 0.55); z-index: 500;
            display: flex; align-items: flex-end; justify-content: center; opacity: 0; pointer-events: none; transition: opacity 0.3s;
        }
        .form-overlay.open { opacity: 1; pointer-events: auto; }
        .form-sheet {
            background: #fff; border-radius: 20px 20px 0 0; width: 100%; max-width: 500px; max-height: 85vh; max-height: 85dvh;
            overflow-y: auto; padding: 20px 18px; padding-bottom: calc(20px + var(--safe-bottom));
            transform: translateY(100%); transition: transform 0.35s cubic-bezier(0.32, 0.72, 0, 1); -webkit-overflow-scrolling: touch;
        }
        .form-overlay.open .form-sheet { transform: translateY(0); }
        .form-sheet h3 { font-size: 18px; font-weight: 700; margin-bottom: 18px; text-align: center; }
        .form-group { margin-bottom: 14px; }
        .form-group label { display: block; font-weight: 600; font-size: 13px; margin-bottom: 5px; }
        .form-group input, .form-group select, .form-group textarea {
            width: 100%; padding: 11px 14px; border: 1.5px solid #ddd; border-radius: var(--radius-xs);
            font-size: 15px; font-family: inherit; background: #fafaf9; color: var(--text);
        }
        .img-upload-area {
            border: 2px dashed #d0c8bb; border-radius: var(--radius-sm); padding: 20px; text-align: center; cursor: pointer;
            background: #fafaf9; position: relative; min-height: 120px; display: flex; flex-direction: column;
            align-items: center; justify-content: center; gap: 8px;
        }
        .img-upload-area img { max-width: 100%; max-height: 200px; border-radius: var(--radius-xs); object-fit: contain; }
        .img-upload-area .placeholder-text { color: #b0a595; font-size: 13px; pointer-events: none; }
        .img-upload-area .placeholder-icon { font-size: 40px; pointer-events: none; }
        .img-upload-area input[type="file"] { position: absolute; inset: 0; opacity: 0; cursor: pointer; }
        .btn-remove-img {
            position: absolute; top: 8px; right: 8px; width: 28px; height: 28px; border-radius: 50%;
            background: rgba(0, 0, 0, 0.5); color: #fff; border: none; cursor: pointer; font-size: 14px;
            display: flex; align-items: center; justify-content: center; z-index: 2;
        }
        .form-buttons { display: flex; gap: 10px; margin-top: 6px; }
        .form-buttons button {
            flex: 1; padding: 13px; border-radius: 24px; font-size: 15px; font-weight: 600;
            cursor: pointer; letter-spacing: 0.5px; border: 1.5px solid #ddd;
        }
        .btn-save { background: var(--primary); color: #fff; border-color: var(--primary); }
        .btn-cancel { background: #fff; color: var(--text); }

        .pwd-dialog {
            position: fixed; inset: 0; z-index: 450; display: flex; align-items: center; justify-content: center;
            background: rgba(0, 0, 0, 0.55); opacity: 0; pointer-events: none; transition: opacity 0.3s;
        }
        .pwd-dialog.open { opacity: 1; pointer-events: auto; }
        .pwd-box { background: #fff; border-radius: var(--radius); padding: 24px 20px; width: 280px; text-align: center; }
        .pwd-box input {
            width: 100%; padding: 10px 14px; border: 1.5px solid #ddd; border-radius: 20px; font-size: 16px;
            text-align: center; font-family: inherit; letter-spacing: 4px; margin-bottom: 12px;
        }
        .pwd-box button { padding: 10px 30px; border-radius: 20px; background: var(--primary); color: #fff; border: none; font-size: 14px; font-weight: 600; cursor: pointer; }
        .pwd-hint { font-size: 11px; color: #aaa; margin-top: 8px; }

        @media (max-width: 360px) {
            .menu-grid { grid-template-columns: repeat(2, 1fr); gap: 8px; padding: 8px; }
            .dish-info { padding: 8px 10px 10px; }
            .dish-name { font-size: 13px; }
            .dish-price { font-size: 15px; }
            .cart-total { font-size: 17px; }
        }
    </style>
</head>
<body>
    <header class="header">
        <div class="logo"><span class="icon">🍽️</span><span>家庭点菜</span></div>
        <div class="header-actions">
            <button class="btn-icon" id="btnAdmin" title="管理菜品">⚙️</button>
        </div>
    </header>

    <nav class="category-bar" id="categoryBar"></nav>
    <main class="menu-grid" id="menuGrid"></main>

    <div class="cart-bar" id="cartBar">
        <div class="cart-bar-left">
            <div class="cart-icon-wrap" id="cartIconWrap">
                🛒
                <span class="cart-count-badge" id="cartCountBadge" style="display:none;">0</span>
            </div>
            <span class="cart-total" id="cartTotal"><span class="symbol">¥</span>0.00</span>
        </div>
        <div class="cart-bar-right">
            <span id="cartItemCount">0件</span>
            <span class="arrow" id="cartArrow">⌃</span>
        </div>
    </div>

    <div class="cart-overlay" id="cartOverlay"></div>
    <div class="cart-panel" id="cartPanel">
        <div class="cart-panel-header">
            <h3>🛒 已点菜品</h3>
            <button class="btn-clear" id="btnClearCart">清空</button>
        </div>
        <div class="cart-panel-list" id="cartPanelList"></div>
        <div class="cart-panel-footer">
            <span class="cart-panel-total" id="cartPanelTotal"><span class="symbol">¥</span>0.00</span>
            <button class="btn-submit" id="btnSubmitOrder">✅ 确认下单</button>
        </div>
    </div>

    <div class="toast" id="toast"></div>

    <div class="pwd-dialog" id="pwdDialog">
        <div class="pwd-box">
            <h4>🔐 输入管理密码</h4>
            <input type="password" id="pwdInput" placeholder="请输入密码" maxlength="10" autocomplete="off">
            <button id="btnPwdConfirm">确认</button>
            <p class="pwd-hint">默认密码：<strong>8888</strong></p>
        </div>
    </div>

    <div class="admin-overlay" id="adminOverlay"></div>
    <div class="admin-panel" id="adminPanel">
        <div class="admin-header">
            <h3>⚙️ 菜品管理</h3>
            <button class="btn-close-admin" id="btnCloseAdmin">✕</button>
        </div>
        <div class="admin-list" id="adminList"></div>
        <div class="admin-add-bar">
            <button class="btn-add-dish" id="btnAddDish">＋ 添加新菜品</button>
            <button class="btn-export" id="btnExport" title="备份数据">📤</button>
            <button class="btn-export" id="btnImport" title="恢复数据">📥</button>
        </div>
        <input type="file" id="importFileInput" accept=".json" style="display:none;">
    </div>

    <div class="form-overlay" id="formOverlay">
        <div class="form-sheet" id="formSheet">
            <h3 id="formTitle">添加菜品</h3>
            <div class="form-group">
                <label>菜品名称 *</label>
                <input type="text" id="dishNameInput" placeholder="例如：红烧排骨" maxlength="30">
            </div>
            <div class="form-group">
                <label>分类 *</label>
                <select id="dishCategoryInput">
                    <option value="热菜">热菜</option>
                    <option value="凉菜">凉菜</option>
                    <option value="汤品">汤品</option>
                    <option value="主食">主食</option>
                    <option value="饮品">饮品</option>
                    <option value="甜品">甜品</option>
                </select>
            </div>
            <div class="form-group">
                <label>价格 (元) *</label>
                <input type="number" id="dishPriceInput" placeholder="例如：38" min="0" step="0.01">
            </div>
            <div class="form-group">
                <label>描述（可选）</label>
                <textarea id="dishDescInput" placeholder="简短描述这道菜..." maxlength="80"></textarea>
            </div>
            <div class="form-group">
                <label>菜品图片</label>
                <div class="img-upload-area" id="imgUploadArea">
                    <span class="placeholder-icon">📷</span>
                    <span class="placeholder-text">点击上传图片</span>
                    <img id="imgPreview" src="" alt="预览" style="display:none;">
                    <button class="btn-remove-img" id="btnRemoveImg" style="display:none;" title="移除图片">✕</button>
                    <input type="file" id="imgFileInput" accept="image/*">
                </div>
            </div>
            <div class="form-buttons">
                <button class="btn-cancel" id="btnFormCancel">取消</button>
                <button class="btn-save" id="btnFormSave">保存</button>
            </div>
        </div>
    </div>

    <script>
        (function() {
            const STORAGE_KEY = 'family_dinner_dishes_v2';
            const ADMIN_PASSWORD = '8888';
            const MAX_IMG_WIDTH = 500;
            const MAX_IMG_HEIGHT = 500;
            const IMG_QUALITY = 0.75;

            const CATEGORIES = ['全部', '热菜', '凉菜', '汤品', '主食', '饮品', '甜品'];

            const PRESET_DISHES = [
                { id: 'p1', name: '红烧排骨', category: '热菜', price: 48, desc: '酱香浓郁，软烂入味', emoji: '🍖' },
                { id: 'p2', name: '麻婆豆腐', category: '热菜', price: 22, desc: '麻辣鲜香，下饭神器', emoji: '🫘' },
                { id: 'p3', name: '清炒时蔬', category: '热菜', price: 18, desc: '当季新鲜时蔬，清爽可口', emoji: '🥬' },
                { id: 'p4', name: '宫保鸡丁', category: '热菜', price: 32, desc: '经典川味，甜辣交织', emoji: '🍗' },
                { id: 'p5', name: '凉拌黄瓜', category: '凉菜', price: 12, desc: '蒜香爽脆，开胃解腻', emoji: '🥒' },
                { id: 'p6', name: '皮蛋豆腐', category: '凉菜', price: 15, desc: '嫩滑爽口，经典凉菜', emoji: '🥚' },
                { id: 'p7', name: '番茄蛋花汤', category: '汤品', price: 16, desc: '酸甜浓郁，暖心暖胃', emoji: '🍅' },
                { id: 'p8', name: '紫菜蛋花汤', category: '汤品', price: 12, desc: '清淡鲜美，营养丰富', emoji: '🥣' },
                { id: 'p9', name: '白米饭', category: '主食', price: 3, desc: '东北优质大米', emoji: '🍚' },
                { id: 'p10', name: '手工馒头', category: '主食', price: 2, desc: '松软香甜', emoji: '🥟' },
                { id: 'p11', name: '冰镇可乐', category: '饮品', price: 6, desc: '330ml罐装', emoji: '🥤' },
                { id: 'p12', name: '鲜榨橙汁', category: '饮品', price: 15, desc: '新鲜现榨，无添加', emoji: '🍊' },
            ];

            let dishes = [];
            let cart = [];
            let activeCategory = '全部';
            let editingDishId = null;
            let tempImageBase64 = null;

            const $categoryBar = document.getElementById('categoryBar');
            const $menuGrid = document.getElementById('menuGrid');
            const $cartBar = document.getElementById('cartBar');
            const $cartIconWrap = document.getElementById('cartIconWrap');
            const $cartCountBadge = document.getElementById('cartCountBadge');
            const $cartTotal = document.getElementById('cartTotal');
            const $cartItemCount = document.getElementById('cartItemCount');
            const $cartArrow = document.getElementById('cartArrow');
            const $cartOverlay = document.getElementById('cartOverlay');
            const $cartPanel = document.getElementById('cartPanel');
            const $cartPanelList = document.getElementById('cartPanelList');
            const $cartPanelTotal = document.getElementById('cartPanelTotal');
            const $btnClearCart = document.getElementById('btnClearCart');
            const $btnSubmitOrder = document.getElementById('btnSubmitOrder');
            const $toast = document.getElementById('toast');
            const $btnAdmin = document.getElementById('btnAdmin');
            const $pwdDialog = document.getElementById('pwdDialog');
            const $pwdInput = document.getElementById('pwdInput');
            const $btnPwdConfirm = document.getElementById('btnPwdConfirm');
            const $adminOverlay = document.getElementById('adminOverlay');
            const $adminPanel = document.getElementById('adminPanel');
            const $adminList = document.getElementById('adminList');
            const $btnCloseAdmin = document.getElementById('btnCloseAdmin');
            const $btnAddDish = document.getElementById('btnAddDish');
            const $btnExport = document.getElementById('btnExport');
            const $btnImport = document.getElementById('btnImport');
            const $importFileInput = document.getElementById('importFileInput');
            const $formOverlay = document.getElementById('formOverlay');
            const $formTitle = document.getElementById('formTitle');
            const $dishNameInput = document.getElementById('dishNameInput');
            const $dishCategoryInput = document.getElementById('dishCategoryInput');
            const $dishPriceInput = document.getElementById('dishPriceInput');
            const $dishDescInput = document.getElementById('dishDescInput');
            const $imgUploadArea = document.getElementById('imgUploadArea');
            const $imgPreview = document.getElementById('imgPreview');
            const $btnRemoveImg = document.getElementById('btnRemoveImg');
            const $imgFileInput = document.getElementById('imgFileInput');
            const $btnFormCancel = document.getElementById('btnFormCancel');
            const $btnFormSave = document.getElementById('btnFormSave');

            function generateId() {
                return 'd_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7);
            }

            function saveDishes() {
                try {
                    localStorage.setItem(STORAGE_KEY, JSON.stringify(dishes));
                    updateStorageInfo();
                } catch (e) {
                    showToast('⚠️ 保存失败：' + e.message);
                }
            }

            function loadDishes() {
                try {
                    const raw = localStorage.getItem(STORAGE_KEY);
                    if (raw) {
                        dishes = JSON.parse(raw);
                        if (!Array.isArray(dishes)) dishes = [];
                    } else {
                        dishes = PRESET_DISHES.map(d => ({ ...d, imageBase64: null }));
                        saveDishes();
                    }
                } catch (e) {
                    dishes = PRESET_DISHES.map(d => ({ ...d, imageBase64: null }));
                    saveDishes();
                }

                let changed = false;
                dishes = dishes.map(d => {
                    const item = { ...d };
                    if (!item.emoji && !item.imageBase64) {
                        item.emoji = getEmojiForCategory(item.category);
                        changed = true;
                    }
                    if (typeof item.desc !== 'string') {
                        item.desc = '';
                        changed = true;
                    }
                    if (typeof item.price !== 'number') {
                        item.price = parseFloat(item.price) || 0;
                        changed = true;
                    }
                    return item;
                });

                if (changed) saveDishes();
            }

            function loadCart() {
                try {
                    const raw = localStorage.getItem('family_dinner_cart_v2');
                    if (raw) {
                        cart = JSON.parse(raw);
                        if (!Array.isArray(cart)) cart = [];
                    }
                } catch (e) {
                    cart = [];
                }
                const dishIds = new Set(dishes.map(d => d.id));
                cart = cart.filter(item => dishIds.has(item.id));
                saveCart();
            }

            function saveCart() {
                try { localStorage.setItem('family_dinner_cart_v2', JSON.stringify(cart)); } catch (e) {}
            }

            function updateStorageInfo() {
                const used = new Blob(Object.keys(localStorage).map(k => localStorage.getItem(k) || '')).size;
                const usedKB = (used / 1024).toFixed(1);
                const limitKB = (5 * 1024).toFixed(0);
                const $info = document.getElementById('storageInfo');
                if ($info) {
                    $info.textContent = `存储用量：${usedKB} KB / ${limitKB} KB`;
                    $info.style.color = used / 1024 > 4000 ? '#e8452d' : '#8b7e6a';
                }
            }

            function showToast(msg) {
                $toast.textContent = msg;
                $toast.classList.add('show');
                clearTimeout($toast._timeout);
                $toast._timeout = setTimeout(() => $toast.classList.remove('show'), 1800);
            }

            function getDishById(id) { return dishes.find(d => d.id === id); }
            function getCartItemByDishId(dishId) { return cart.find(item => item.id === dishId); }
            function getCartTotalQuantity() { return cart.reduce((sum, item) => sum + item.quantity, 0); }
            function getCartTotalPrice() { return cart.reduce((sum, item) => sum + item.price * item.quantity, 0); }
            function formatPrice(price) { return Number(price || 0).toFixed(2); }

            function compressImage(file) {
                return new Promise((resolve, reject) => {
                    if (!file || !file.type.startsWith('image/')) return reject(new Error('请选择图片文件'));
                    if (file.size > 8 * 1024 * 1024) return reject(new Error('图片文件过大，请选择小于8MB的图片'));
                    const reader = new FileReader();
                    reader.onload = e => {
                        const img = new Image();
                        img.onload = () => {
                            let w = img.width, h = img.height;
                            if (w > MAX_IMG_WIDTH || h > MAX_IMG_HEIGHT) {
                                const ratio = Math.min(MAX_IMG_WIDTH / w, MAX_IMG_HEIGHT / h);
                                w = Math.round(w * ratio);
                                h = Math.round(h * ratio);
                            }
                            const canvas = document.createElement('canvas');
                            canvas.width = w; canvas.height = h;
                            const ctx = canvas.getContext('2d');
                            ctx.drawImage(img, 0, 0, w, h);
                            resolve(canvas.toDataURL('image/jpeg', IMG_QUALITY));
                        };
                        img.onerror = () => reject(new Error('图片加载失败'));
                        img.src = e.target.result;
                    };
                    reader.onerror = () => reject(new Error('文件读取失败'));
                    reader.readAsDataURL(file);
                });
            }

            function renderCategoryBar() {
                $categoryBar.innerHTML = CATEGORIES.map(cat => `<span class="category-tag${cat === activeCategory ? ' active' : ''}" data-category="${cat}">${cat}</span>`).join('');
                $categoryBar.querySelectorAll('.category-tag').forEach(tag => {
                    tag.addEventListener('click', function() {
                        activeCategory = this.dataset.category;
                        renderCategoryBar();
                        renderMenuGrid();
                    });
                });
            }

            function getFilteredDishes() {
                return activeCategory === '全部' ? dishes : dishes.filter(d => d.category === activeCategory);
            }

            function renderMenuGrid() {
                const filtered = getFilteredDishes();
                if (filtered.length === 0) {
                    $menuGrid.innerHTML = `<div class="empty-state" style="grid-column:1/-1;"><span class="icon">🍽️</span><p>暂无菜品</p><p style="font-size:12px;color:#bbb;">点击右上角 ⚙️ 添加菜品</p></div>`;
                    return;
                }
                $menuGrid.innerHTML = filtered.map(d => {
                    const cartItem = getCartItemByDishId(d.id);
                    const qty = cartItem ? cartItem.quantity : 0;
                    const imgHTML = d.imageBase64 ? `<img src="${d.imageBase64}" alt="${d.name}" loading="lazy">` : `<div class="dish-img-placeholder">${d.emoji || '🍽️'}</div>`;
                    const qtyCtrlHTML = qty > 0
                        ? `<div class="dish-qty-ctrl"><button class="qty-minus" data-dish-id="${d.id}">−</button><span class="qty-num">${qty}</span><button class="qty-plus" data-dish-id="${d.id}">+</button></div>`
                        : `<button class="dish-add-btn" data-dish-id="${d.id}">+</button>`;
                    return `<div class="dish-card" data-dish-id="${d.id}"><div class="dish-img-wrap">${imgHTML}</div><div class="dish-info"><div class="dish-name">${escapeHTML(d.name)}</div>${d.desc ? `<div class="dish-desc">${escapeHTML(d.desc)}</div>` : ''}<div class="dish-bottom"><span class="dish-price"><span class="symbol">¥</span>${formatPrice(d.price)}</span>${qtyCtrlHTML}</div></div></div>`;
                }).join('');

                $menuGrid.querySelectorAll('.dish-add-btn').forEach(btn => btn.addEventListener('click', e => { e.stopPropagation(); addToCart(btn.dataset.dishId); }));
                $menuGrid.querySelectorAll('.qty-minus').forEach(btn => btn.addEventListener('click', e => { e.stopPropagation(); decreaseCartItem(btn.dataset.dishId); }));
                $menuGrid.querySelectorAll('.qty-plus').forEach(btn => btn.addEventListener('click', e => { e.stopPropagation(); addToCart(btn.dataset.dishId); }));
                $menuGrid.querySelectorAll('.dish-card').forEach(card => {
                    card.addEventListener('click', function() {
                        addToCart(this.dataset.dishId);
                        this.classList.add('highlight');
                        setTimeout(() => this.classList.remove('highlight'), 600);
                    });
                });
            }

            function renderCartBar() {
                const totalQty = getCartTotalQuantity();
                const totalPrice = getCartTotalPrice();
                if (totalQty > 0) {
                    $cartCountBadge.style.display = 'flex';
                    $cartCountBadge.textContent = totalQty;
                    $cartTotal.innerHTML = `<span class="symbol">¥</span>${formatPrice(totalPrice)}`;
                    $cartItemCount.textContent = totalQty + '件';
                } else {
                    $cartCountBadge.style.display = 'none';
                    $cartTotal.innerHTML = `<span class="symbol">¥</span>0.00`;
                    $cartItemCount.textContent = '0件';
                }
            }

            function renderCartPanel() {
                if (cart.length === 0) {
                    $cartPanelList.innerHTML = `<div class="empty-state"><span class="icon">🛒</span><p>购物车空空如也</p><p style="font-size:12px;color:#bbb;">点击菜品即可添加</p></div>`;
                } else {
                    $cartPanelList.innerHTML = cart.map(item => {
                        const imgHTML = item.imageBase64 ? `<img class="cart-item-img" src="${item.imageBase64}" alt="${item.name}">` : `<div class="cart-item-img placeholder">${item.emoji || '🍽️'}</div>`;
                        return `<div class="cart-item">${imgHTML}<div class="cart-item-info"><div class="cart-item-name">${escapeHTML(item.name)}</div><div class="cart-item-price">¥${formatPrice(item.price)} / 份</div></div><div class="cart-item-ctrl"><button class="cart-qty-minus" data-dish-id="${item.id}">−</button><span class="qty">${item.quantity}</span><button class="cart-qty-plus" data-dish-id="${item.id}">+</button></div></div>`;
                    }).join('');
                    $cartPanelList.querySelectorAll('.cart-qty-minus').forEach(btn => btn.addEventListener('click', function() { decreaseCartItem(this.dataset.dishId); }));
                    $cartPanelList.querySelectorAll('.cart-qty-plus').forEach(btn => btn.addEventListener('click', function() { addToCart(this.dataset.dishId); }));
                }
                $cartPanelTotal.innerHTML = `<span class="symbol">¥</span>${formatPrice(getCartTotalPrice())}`;
            }

            function renderAdminList() {
                if (dishes.length === 0) {
                    $adminList.innerHTML = `<div class="empty-state"><span class="icon">📋</span><p>还没有菜品</p><p style="font-size:12px;color:#bbb;">点击下方按钮添加</p></div>`;
                } else {
                    $adminList.innerHTML = dishes.map(d => {
                        const imgHTML = d.imageBase64 ? `<img class="admin-dish-img" src="${d.imageBase64}" alt="${d.name}">` : `<div class="admin-dish-img placeholder">${d.emoji || '🍽️'}</div>`;
                        return `<div class="admin-dish-item">${imgHTML}<div class="admin-dish-info"><div class="admin-dish-name">${escapeHTML(d.name)}</div><div class="admin-dish-meta">${d.category} · ¥${formatPrice(d.price)}</div></div><div class="admin-dish-actions"><button class="btn-sm" data-edit-id="${d.id}">✏️ 编辑</button><button class="btn-sm danger" data-delete-id="${d.id}">🗑️</button></div></div>`;
                    }).join('');
                    const infoDiv = document.createElement('div');
                    infoDiv.id = 'storageInfo';
                    infoDiv.style.cssText = 'text-align:center;font-size:11px;padding:10px;margin-top:4px;color:#8b7e6a;';
                    $adminList.appendChild(infoDiv);
                    updateStorageInfo();
                }
                $adminList.querySelectorAll('[data-edit-id]').forEach(btn => btn.addEventListener('click', function() { openDishForm(this.dataset.editId); }));
                $adminList.querySelectorAll('[data-delete-id]').forEach(btn => btn.addEventListener('click', function() { deleteDish(this.dataset.deleteId); }));
            }

            function escapeHTML(str) {
                const div = document.createElement('div');
                div.textContent = str;
                return div.innerHTML;
            }

            function addToCart(dishId) {
                const dish = getDishById(dishId);
                if (!dish) return;
                const existing = getCartItemByDishId(dishId);
                if (existing) existing.quantity += 1;
                else cart.push({ id: dish.id, name: dish.name, price: dish.price, imageBase64: dish.imageBase64 || null, emoji: dish.emoji || '🍽️', quantity: 1 });
                saveCart();
                refreshAllViews();
                $cartIconWrap.classList.remove('bump');
                void $cartIconWrap.offsetWidth;
                $cartIconWrap.classList.add('bump');
                showToast(`✅ 已添加：${dish.name}`);
            }

            function decreaseCartItem(dishId) {
                const existing = getCartItemByDishId(dishId);
                if (!existing) return;
                if (existing.quantity > 1) existing.quantity -= 1;
                else cart = cart.filter(item => item.id !== dishId);
                saveCart();
                refreshAllViews();
            }

            function clearCart() {
                if (cart.length === 0) return;
                if (confirm('确定要清空购物车吗？')) {
                    cart = [];
                    saveCart();
                    refreshAllViews();
                    closeCartPanel();
                    showToast('购物车已清空');
                }
            }

            function submitOrder() {
                if (cart.length === 0) return showToast('购物车是空的，请先点菜');
                let summary = '📋 点菜清单\n' + '═'.repeat(20) + '\n';
                cart.forEach((item, i) => summary += `${i + 1}. ${item.name} ×${item.quantity}  ¥${formatPrice(item.price * item.quantity)}\n`);
                summary += '═'.repeat(20) + '\n';
                summary += `💰 合计：¥${formatPrice(getCartTotalPrice())}\n`;
                summary += `📅 ${new Date().toLocaleString()}\n`;
                summary += '🏠 家庭点菜 · 祝用餐愉快！';
                if (navigator.clipboard && navigator.clipboard.writeText) {
                    navigator.clipboard.writeText(summary).then(() => showToast('✅ 清单已复制到剪贴板！')).catch(() => alert(summary));
                } else {
                    alert(summary);
                }
                closeCartPanel();
            }

            function openCartPanel() {
                $cartOverlay.classList.add('open');
                $cartPanel.classList.add('open');
                $cartArrow.classList.add('up');
                renderCartPanel();
                document.body.style.overflow = 'hidden';
            }
            function closeCartPanel() {
                $cartOverlay.classList.remove('open');
                $cartPanel.classList.remove('open');
                $cartArrow.classList.remove('up');
                document.body.style.overflow = '';
            }

            function openAdminPanel() {
                $adminOverlay.classList.add('open');
                $adminPanel.classList.add('open');
                renderAdminList();
                document.body.style.overflow = 'hidden';
            }
            function closeAdminPanel() {
                $adminOverlay.classList.remove('open');
                $adminPanel.classList.remove('open');
                document.body.style.overflow = '';
                refreshAllViews();
            }

            function showPwdDialog() {
                $pwdDialog.classList.add('open');
                $pwdInput.value = '';
                $pwdInput.focus();
            }
            function hidePwdDialog() { $pwdDialog.classList.remove('open'); }
            function verifyPassword() {
                const input = $pwdInput.value.trim();
                if (input === ADMIN_PASSWORD) {
                    hidePwdDialog();
                    openAdminPanel();
                } else if (input === '') {
                    showToast('请输入密码');
                } else {
                    showToast('❌ 密码错误');
                    $pwdInput.value = '';
                    $pwdInput.focus();
                }
            }

            function openDishForm(dishId = null) {
                editingDishId = dishId;
                tempImageBase64 = null;
                if (dishId) {
                    const dish = getDishById(dishId);
                    if (!dish) return;
                    $formTitle.textContent = '编辑菜品';
                    $dishNameInput.value = dish.name;
                    $dishCategoryInput.value = dish.category;
                    $dishPriceInput.value = dish.price;
                    $dishDescInput.value = dish.desc || '';
                    tempImageBase64 = dish.imageBase64 || null;
                } else {
                    $formTitle.textContent = '添加新菜品';
                    $dishNameInput.value = '';
                    $dishCategoryInput.value = '热菜';
                    $dishPriceInput.value = '';
                    $dishDescInput.value = '';
                }
                updateImagePreview();
                $formOverlay.classList.add('open');
                document.body.style.overflow = 'hidden';
                setTimeout(() => $dishNameInput.focus(), 400);
            }

            function closeDishForm() {
                $formOverlay.classList.remove('open');
                document.body.style.overflow = '';
                editingDishId = null;
                tempImageBase64 = null;
                $imgFileInput.value = '';
            }

            function updateImagePreview() {
                if (tempImageBase64) {
                    $imgPreview.src = tempImageBase64;
                    $imgPreview.style.display = 'block';
                    $btnRemoveImg.style.display = 'flex';
                    $imgUploadArea.querySelector('.placeholder-icon').style.display = 'none';
                    $imgUploadArea.querySelector('.placeholder-text').style.display = 'none';
                } else {
                    $imgPreview.src = '';
                    $imgPreview.style.display = 'none';
                    $btnRemoveImg.style.display = 'none';
                    $imgUploadArea.querySelector('.placeholder-icon').style.display = '';
                    $imgUploadArea.querySelector('.placeholder-text').style.display = '';
                }
            }

            function saveDishForm() {
                const isEditing = !!editingDishId;
                const name = $dishNameInput.value.trim();
                const category = $dishCategoryInput.value;
                const priceStr = $dishPriceInput.value.trim();
                const desc = $dishDescInput.value.trim();

                if (!name) return showToast('请输入菜品名称'), $dishNameInput.focus();
                if (!priceStr || isNaN(parseFloat(priceStr)) || parseFloat(priceStr) < 0) return showToast('请输入有效价格'), $dishPriceInput.focus();

                const price = Math.round(parseFloat(priceStr) * 100) / 100;

                if (isEditing) {
                    const dish = getDishById(editingDishId);
                    if (dish) {
                        dish.name = name;
                        dish.category = category;
                        dish.price = price;
                        dish.desc = desc;
                        dish.imageBase64 = tempImageBase64 || null;
                        if (!dish.emoji && !dish.imageBase64) dish.emoji = getEmojiForCategory(category);

                        const cartItem = getCartItemByDishId(editingDishId);
                        if (cartItem) {
                            cartItem.name = name;
                            cartItem.price = price;
                            cartItem.imageBase64 = tempImageBase64 || null;
                            cartItem.emoji = dish.emoji || '🍽️';
                            saveCart();
                        }
                    }
                } else {
                    dishes.push({
                        id: generateId(),
                        name,
                        category,
                        price,
                        desc,
                        imageBase64: tempImageBase64 || null,
                        emoji: getEmojiForCategory(category),
                    });
                }

                saveDishes();
                renderAdminList();
                refreshAllViews();
                closeDishForm();
                showToast(isEditing ? '✅ 菜品已更新' : '✅ 新菜品已添加');
            }

            function getEmojiForCategory(category) {
                const map = { '热菜': '🍳', '凉菜': '🥗', '汤品': '🥣', '主食': '🍚', '饮品': '🥤', '甜品': '🍰' };
                return map[category] || '🍽️';
            }

            function deleteDish(dishId) {
                const dish = getDishById(dishId);
                if (!dish) return;
                if (!confirm(`确定要删除「${dish.name}」吗？\n\n该操作不可恢复。`)) return;
                dishes = dishes.filter(d => d.id !== dishId);
                cart = cart.filter(item => item.id !== dishId);
                saveDishes();
                saveCart();
                renderAdminList();
                refreshAllViews();
                showToast('🗑️ 已删除：' + dish.name);
            }

            function exportData() {
                try {
                    const data = JSON.stringify(dishes, null, 2);
                    const blob = new Blob([data], { type: 'application/json' });
                    const url = URL.createObjectURL(blob);
                    const a = document.createElement('a');
                    a.href = url;
                    a.download = `家庭点菜_备份_${new Date().toISOString().slice(0, 10)}.json`;
                    document.body.appendChild(a);
                    a.click();
                    document.body.removeChild(a);
                    URL.revokeObjectURL(url);
                    showToast('📤 数据已导出');
                } catch (e) {
                    showToast('导出失败：' + e.message);
                }
            }

            function normalizeImportedDish(item) {
                return {
                    id: String(item.id || generateId()),
                    name: String(item.name || '').trim(),
                    category: String(item.category || '热菜'),
                    price: Number(item.price) || 0,
                    desc: typeof item.desc === 'string' ? item.desc : '',
                    imageBase64: typeof item.imageBase64 === 'string' ? item.imageBase64 : null,
                    emoji: item.emoji || getEmojiForCategory(item.category),
                };
            }

            function importData(file) {
                if (!file) return;
                if (!confirm('导入将覆盖当前所有菜品数据，确定继续吗？')) {
                    $importFileInput.value = '';
                    return;
                }
                const reader = new FileReader();
                reader.onload = function(e) {
                    try {
                        const data = JSON.parse(e.target.result);
                        if (!Array.isArray(data)) throw new Error('数据格式错误');
                        const next = data.map(normalizeImportedDish).filter(item => item.name);
                        if (next.length === 0) throw new Error('没有可导入的菜品');
                        dishes = next;
                        const dishIds = new Set(dishes.map(d => d.id));
                        cart = cart.filter(item => dishIds.has(item.id));
                        saveDishes();
                        saveCart();
                        refreshAllViews();
                        renderAdminList();
                        showToast(`📥 成功导入 ${dishes.length} 道菜品`);
                    } catch (e) {
                        showToast('❌ 导入失败：' + e.message);
                    }
                };
                reader.onerror = function() { showToast('❌ 文件读取失败'); };
                reader.readAsText(file);
                $importFileInput.value = '';
            }

            function refreshAllViews() {
                renderCategoryBar();
                renderMenuGrid();
                renderCartBar();
                if ($cartPanel.classList.contains('open')) renderCartPanel();
            }

            $cartBar.addEventListener('click', function() {
                if ($cartPanel.classList.contains('open')) closeCartPanel();
                else openCartPanel();
            });
            $cartOverlay.addEventListener('click', closeCartPanel);
            $btnClearCart.addEventListener('click', function(e) { e.stopPropagation(); clearCart(); });
            $btnSubmitOrder.addEventListener('click', function(e) { e.stopPropagation(); submitOrder(); });

            $btnAdmin.addEventListener('click', showPwdDialog);
            $btnPwdConfirm.addEventListener('click', verifyPassword);
            $pwdInput.addEventListener('keydown', function(e) { if (e.key === 'Enter') verifyPassword(); });
            $pwdDialog.addEventListener('click', function(e) { if (e.target === $pwdDialog) hidePwdDialog(); });

            $btnCloseAdmin.addEventListener('click', closeAdminPanel);
            $adminOverlay.addEventListener('click', closeAdminPanel);
            $btnAddDish.addEventListener('click', function() { openDishForm(null); });
            $btnExport.addEventListener('click', exportData);
            $btnImport.addEventListener('click', function() { $importFileInput.click(); });
            $importFileInput.addEventListener('change', function() {
                if (this.files && this.files[0]) importData(this.files[0]);
            });

            $btnFormCancel.addEventListener('click', closeDishForm);
            $btnFormSave.addEventListener('click', saveDishForm);
            $formOverlay.addEventListener('click', function(e) { if (e.target === $formOverlay) closeDishForm(); });

            $imgFileInput.addEventListener('change', async function() {
                if (this.files && this.files[0]) {
                    try {
                        tempImageBase64 = await compressImage(this.files[0]);
                        updateImagePreview();
                        showToast('📷 图片已就绪');
                    } catch (err) {
                        showToast('⚠️ ' + err.message);
                    }
                    this.value = '';
                }
            });
            $btnRemoveImg.addEventListener('click', function(e) {
                e.stopPropagation(); e.preventDefault();
                tempImageBase64 = null;
                updateImagePreview();
                $imgFileInput.value = '';
            });

            document.addEventListener('keydown', function(e) {
                if (e.key === 'Escape') {
                    if ($formOverlay.classList.contains('open')) closeDishForm();
                    else if ($cartPanel.classList.contains('open')) closeCartPanel();
                    else if ($adminPanel.classList.contains('open')) closeAdminPanel();
                    else if ($pwdDialog.classList.contains('open')) hidePwdDialog();
                }
            });

            let touchStartY = 0;
            $cartPanel.addEventListener('touchstart', function(e) { touchStartY = e.touches[0].clientY; }, { passive: true });
            $cartPanel.addEventListener('touchmove', function(e) {
                const deltaY = e.touches[0].clientY - touchStartY;
                if (deltaY > 60 && $cartPanel.scrollTop <= 0) closeCartPanel();
            }, { passive: true });

            function init() {
                loadDishes();
                loadCart();
                refreshAllViews();
                updateStorageInfo();
            }

            init();
        })();
    </script>
</body>
</html>
