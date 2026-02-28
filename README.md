<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>薄暮电竞绩效</title>
    <!-- 腾讯云 CloudBase SDK -->
    <script src="https://imgcache.qq.com/qcloud/cloudbase-js-sdk/1.1.1/cloudbase.full.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #667eea;
            --primary-dark: #764ba2;
            --success: #52c41a;
            --warning: #fa8c16;
            --danger: #ff4d4f;
            --bg: #f0f2f5;
            --card-bg: #ffffff;
            --text: #333333;
            --text-secondary: #666666;
            --border: #e8e8e8;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            background: var(--bg);
            color: var(--text);
            line-height: 1.6;
            min-height: 100vh;
        }

        .login-container {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            padding: 20px;
        }

        .login-box {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 40px 30px;
            width: 100%;
            max-width: 400px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        }

        .logo {
            text-align: center;
            margin-bottom: 30px;
        }

        .logo h1 {
            font-size: 32px;
            color: var(--primary);
            margin-bottom: 8px;
        }

        .logo p {
            color: var(--text-secondary);
            font-size: 14px;
        }

        .input-group {
            margin-bottom: 20px;
        }

        .input-group label {
            display: block;
            margin-bottom: 8px;
            color: var(--text-secondary);
            font-size: 14px;
            font-weight: 500;
        }

        .input-group input {
            width: 100%;
            padding: 12px 16px;
            border: 2px solid var(--border);
            border-radius: 10px;
            font-size: 16px;
            transition: all 0.3s;
        }

        .input-group input:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .btn {
            width: 100%;
            padding: 14px;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            margin-bottom: 12px;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
        }

        .btn-success {
            background: var(--success);
            color: white;
        }

        .btn-warning {
            background: var(--warning);
            color: white;
        }

        .btn-danger {
            background: var(--danger);
            color: white;
        }

        .btn-secondary {
            background: #f0f0f0;
            color: var(--text);
        }

        .btn-small {
            padding: 6px 12px;
            font-size: 13px;
            width: auto;
            display: inline-block;
            margin: 0 4px 0 0;
        }

        .btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }

        .link {
            text-align: center;
            color: var(--primary);
            cursor: pointer;
            font-size: 14px;
            margin-top: 15px;
        }

        .link:hover {
            text-decoration: underline;
        }

        .app-container {
            display: none;
            min-height: 100vh;
        }

        .header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            padding: 20px;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 4px 20px rgba(0,0,0,0.1);
        }

        .header-content {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .header h2 {
            font-size: 20px;
            font-weight: 600;
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 15px;
            font-size: 14px;
        }

        .logout-btn {
            background: rgba(255,255,255,0.2);
            border: 1px solid rgba(255,255,255,0.3);
            color: white;
            padding: 6px 16px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 13px;
            transition: all 0.3s;
        }

        .logout-btn:hover {
            background: rgba(255,255,255,0.3);
        }

        .main-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: var(--card-bg);
            border-radius: 16px;
            padding: 24px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.08);
            transition: transform 0.3s;
        }

        .stat-card:hover {
            transform: translateY(-5px);
        }

        .stat-card h3 {
            font-size: 14px;
            color: var(--text-secondary);
            margin-bottom: 8px;
            font-weight: 500;
        }

        .stat-card .number {
            font-size: 32px;
            font-weight: 700;
            color: var(--primary);
        }

        .stat-card .number.success { color: var(--success); }
        .stat-card .number.warning { color: var(--warning); }
        .stat-card .number.danger { color: var(--danger); }

        .card {
            background: var(--card-bg);
            border-radius: 16px;
            padding: 24px;
            margin-bottom: 20px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.08);
        }

        .card-title {
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 20px;
            padding-left: 12px;
            border-left: 4px solid var(--primary);
        }

        .card-title.warning {
            border-left-color: var(--warning);
            color: var(--warning);
        }

        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .form-group {
            margin-bottom: 5px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: var(--text-secondary);
            font-size: 14px;
            font-weight: 500;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid var(--border);
            border-radius: 10px;
            font-size: 15px;
            transition: all 0.3s;
            font-family: inherit;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .form-group textarea {
            resize: vertical;
            min-height: 80px;
        }

        .table-container {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th, td {
            padding: 14px;
            text-align: left;
            border-bottom: 1px solid var(--border);
        }

        th {
            background: #fafafa;
            font-weight: 600;
            color: var(--text-secondary);
            font-size: 13px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        tr:hover {
            background: #fafafa;
        }

        .tag {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
        }

        .tag-success {
            background: #f6ffed;
            color: var(--success);
            border: 1px solid #b7eb8f;
        }

        .tag-warning {
            background: #fff7e6;
            color: var(--warning);
            border: 1px solid #ffd591;
        }

        .tag-danger {
            background: #fff1f0;
            color: var(--danger);
            border: 1px solid #ffa39e;
        }

        .ongoing-order {
            background: linear-gradient(135deg, #fff7e6 0%, #fff1e6 100%);
            border: 2px solid var(--warning);
            border-radius: 16px;
            padding: 24px;
            margin-bottom: 15px;
        }

        .ongoing-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .ongoing-title {
            font-size: 20px;
            font-weight: 700;
            color: var(--warning);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .pulse {
            width: 12px;
            height: 12px;
            background: var(--warning);
            border-radius: 50%;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { box-shadow: 0 0 0 0 rgba(250, 140, 22, 0.7); }
            70% { box-shadow: 0 0 0 10px rgba(250, 140, 22, 0); }
            100% { box-shadow: 0 0 0 0 rgba(250, 140, 22, 0); }
        }

        .order-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }

        .info-item {
            background: white;
            padding: 15px;
            border-radius: 10px;
        }

        .info-item label {
            font-size: 12px;
            color: var(--text-secondary);
            display: block;
            margin-bottom: 4px;
        }

        .info-item value {
            font-size: 16px;
            font-weight: 600;
            color: var(--text);
        }

        .action-btns {
            display: flex;
            gap: 12px;
            flex-wrap: wrap;
        }

        .action-btns .btn {
            flex: 1;
            min-width: 120px;
            margin-bottom: 0;
        }

        .employee-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px;
            border-bottom: 1px solid var(--border);
            cursor: pointer;
            transition: all 0.3s;
        }

        .employee-item:hover {
            background: #fafafa;
            transform: translateX(5px);
        }

        .employee-item:last-child {
            border-bottom: none;
        }

        .employee-info h4 {
            font-size: 16px;
            margin-bottom: 4px;
        }

        .employee-info .meta {
            font-size: 13px;
            color: var(--text-secondary);
        }

        .employee-info .pwd {
            font-family: monospace;
            background: #f0f0f0;
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 12px;
            margin-left: 8px;
        }

        .arrow {
            color: #ccc;
            font-size: 20px;
        }

        .filter-bar {
            display: flex;
            gap: 15px;
            margin-bottom: 20px;
            flex-wrap: wrap;
            align-items: center;
        }

        .filter-bar select,
        .filter-bar input {
            padding: 10px 16px;
            border: 2px solid var(--border);
            border-radius: 8px;
            font-size: 14px;
            min-width: 150px;
        }

        .empty-state {
            text-align: center;
            padding: 60px 20px;
            color: var(--text-secondary);
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 200;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .modal.show {
            display: flex;
        }

        .modal-content {
            background: white;
            border-radius: 20px;
            padding: 30px;
            max-width: 500px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
            animation: modalSlide 0.3s ease;
        }

        @keyframes modalSlide {
            from { transform: translateY(-50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .modal-header h3 {
            font-size: 20px;
        }

        .close-btn {
            background: none;
            border: none;
            font-size: 24px;
            cursor: pointer;
            color: #999;
        }

        .toast {
            position: fixed;
            top: 20px;
            right: 20px;
            background: white;
            padding: 16px 24px;
            border-radius: 12px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            display: flex;
            align-items: center;
            gap: 12px;
            z-index: 1000;
            transform: translateX(400px);
            transition: transform 0.3s ease;
            max-width: 350px;
        }

        .toast.show {
            transform: translateX(0);
        }

        .toast.success {
            border-left: 4px solid var(--success);
        }

        .toast.error {
            border-left: 4px solid var(--danger);
        }

        .toast-icon {
            font-size: 24px;
        }

        .loading {
            display: inline-block;
            width: 20px;
            height: 20px;
            border: 3px solid rgba(255,255,255,.3);
            border-radius: 50%;
            border-top-color: white;
            animation: spin 1s ease-in-out infinite;
            margin-right: 8px;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        .hidden {
            display: none !important;
        }

        @media (max-width: 768px) {
            .login-box {
                padding: 30px 20px;
            }

            .header-content {
                flex-direction: column;
                gap: 10px;
                text-align: center;
            }

            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
                gap: 12px;
            }

            .stat-card {
                padding: 16px;
            }

            .stat-card .number {
                font-size: 24px;
            }

            .form-grid {
                grid-template-columns: 1fr;
            }

            .action-btns {
                flex-direction: column;
            }

            .action-btns .btn {
                width: 100%;
            }

            table {
                font-size: 13px;
            }

            th, td {
                padding: 10px 8px;
            }
        }
    </style>
</head>
<body>
    <div id="loginPage" class="login-container">
        <div class="login-box">
            <div class="logo">
                <h1>薄暮电竞绩效</h1>
                <p>Performance Management System</p>
            </div>
            
            <div id="loginForm">
                <div class="input-group">
                    <label>账号</label>
                    <input type="text" id="loginAccount" placeholder="请输入账号">
                </div>
                <div class="input-group">
                    <label>密码</label>
                    <input type="password" id="loginPassword" placeholder="请输入密码">
                </div>
                <button class="btn btn-primary" onclick="handleLogin()" id="loginBtn">登录</button>
                <div class="link" onclick="showRegister()">员工注册入口 ></div>
            </div>

            <div id="registerForm" class="hidden">
                <div class="input-group">
                    <label>设置账号</label>
                    <input type="text" id="regAccount" placeholder="请输入账号">
                </div>
                <div class="input-group">
                    <label>设置密码</label>
                    <input type="password" id="regPassword" placeholder="请输入密码">
                </div>
                <div class="input-group">
                    <label>确认密码</label>
                    <input type="password" id="regConfirmPwd" placeholder="请再次输入密码">
                </div>
                <button class="btn btn-success" onclick="handleRegister()" id="regBtn">注册</button>
                <button class="btn btn-secondary" onclick="showLogin()">返回登录</button>
            </div>
        </div>
    </div>

    <div id="appContainer" class="app-container">
        <div class="header">
            <div class="header-content">
                <h2 id="pageTitle">薄暮电竞绩效</h2>
                <div class="user-info">
                    <span id="currentUser"></span>
                    <button class="logout-btn" onclick="logout()">退出登录</button>
                </div>
            </div>
        </div>

        <div id="employeeView" class="hidden">
            <div class="main-content">
                <div class="stats-grid">
                    <div class="stat-card">
                        <h3>本月绩效</h3>
                        <div class="number success" id="empMonthlyAmount">¥0.00</div>
                    </div>
                    <div class="stat-card">
                        <h3>进行中</h3>
                        <div class="number warning" id="empPendingCount">0单</div>
                    </div>
                    <div class="stat-card">
                        <h3>本月完成</h3>
                        <div class="number" id="empCompletedCount">0单</div>
                    </div>
                    <div class="stat-card">
                        <h3>累计接单</h3>
                        <div class="number" id="empTotalCount">0单</div>
                    </div>
                </div>

                <div id="ongoingSection" class="hidden">
                    <div class="card-title warning">进行中订单（点击完成）</div>
                    <div id="ongoingList"></div>
                </div>

                <div class="card">
                    <div class="card-title">开始新接单</div>
                    <div class="form-grid">
                        <div class="form-group">
                            <label>日期</label>
                            <input type="date" id="orderDate">
                        </div>
                        <div class="form-group">
                            <label>打单金额 (元)</label>
                            <input type="number" id="orderAmount" placeholder="请输入金额" step="0.01">
                        </div>
                        <div class="form-group">
                            <label>跟谁打的</label>
                            <input type="text" id="orderPartner" placeholder="队友/对手信息">
                        </div>
                        <div class="form-group">
                            <label>打手ID账号</label>
                            <input type="text" id="orderPlayerId" placeholder="打手游戏ID">
                        </div>
                        <div class="form-group">
                            <label>老板ID账号 *</label>
                            <input type="text" id="orderBossId" placeholder="老板游戏ID">
                        </div>
                        <div class="form-group" style="grid-column: 1 / -1;">
                            <label>备注</label>
                            <textarea id="orderRemark" placeholder="其他备注信息..."></textarea>
                        </div>
                    </div>
                    <button class="btn btn-success" onclick="startOrder()" id="startOrderBtn" style="margin-top: 20px;">开始接单</button>
                </div>

                <div class="card">
                    <div class="card-title">近期记录</div>
                    <div class="table-container">
                        <table>
                            <thead>
                                <tr>
                                    <th>日期</th>
                                    <th>金额</th>
                                    <th>老板ID</th>
                                    <th>状态</th>
                                    <th>结算月份</th>
                                    <th>操作</th>
                                </tr>
                            </thead>
                            <tbody id="employeeHistory"></tbody>
                        </table>
                    </div>
                    <div id="emptyHistory" class="empty-state hidden">
                        <div>暂无记录</div>
                    </div>
                </div>
            </div>
        </div>

        <div id="bossView" class="hidden">
            <div class="main-content">
                <div class="stats-grid">
                    <div class="stat-card">
                        <h3>员工总数</h3>
                        <div class="number" id="bossTotalEmployees">0人</div>
                    </div>
                    <div class="stat-card">
                        <h3>本月总绩效</h3>
                        <div class="number success" id="bossMonthlyTotal">¥0.00</div>
                    </div>
                    <div class="stat-card">
                        <h3>本月单数</h3>
                        <div class="number" id="bossMonthlyCount">0单</div>
                    </div>
                    <div class="stat-card">
                        <h3>进行中</h3>
                        <div class="number warning" id="bossPendingTotal">0单</div>
                    </div>
                </div>

                <div class="card">
                    <div class="card-title">员工账号管理</div>
                    <div id="employeeList"></div>
                    <div id="emptyEmployee" class="empty-state hidden">
                        <div>暂无员工账号</div>
                    </div>
                </div>

                <div class="card">
                    <div class="card-title">全店绩效明细</div>
                    <div class="filter-bar">
                        <select id="filterMonth" onchange="filterRecords()"></select>
                        <select id="filterEmployee" onchange="filterRecords()">
                            <option value="">所有员工</option>
                        </select>
                        <select id="filterStatus" onchange="filterRecords()">
                            <option value="">所有状态</option>
                            <option value="0">进行中</option>
                            <option value="1">已完成</option>
                        </select>
                    </div>
                    <div class="table-container">
                        <table>
                            <thead>
                                <tr>
                                    <th>员工</th>
                                    <th>日期</th>
                                    <th>金额</th>
                                    <th>老板ID</th>
                                    <th>打手ID</th>
                                    <th>状态</th>
                                    <th>结算月份</th>
                                </tr>
                            </thead>
                            <tbody id="allRecords"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>

        <div id="employeeModal" class="modal">
            <div class="modal-content">
                <div class="modal-header">
                    <h3 id="modalTitle">员工绩效详情</h3>
                    <button class="close-btn" onclick="closeModal()">&times;</button>
                </div>
                <div class="stats-grid" style="margin-bottom: 20px;">
                    <div class="stat-card">
                        <h3>本月绩效</h3>
                        <div class="number success" id="modalMonthly">¥0.00</div>
                    </div>
                    <div class="stat-card">
                        <h3>本月单数</h3>
                        <div class="number" id="modalCount">0单</div>
                    </div>
                </div>
                <div class="table-container">
                    <table>
                        <thead>
                            <tr>
                                <th>日期</th>
                                <th>金额</th>
                                <th>老板ID</th>
                                <th>状态</th>
                            </tr>
                        </thead>
                        <tbody id="modalRecords"></tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <div id="toast" class="toast">
        <span class="toast-icon" id="toastIcon">✓</span>
        <span id="toastMessage">操作成功</span>
    </div>

    <script>
        // 腾讯云配置
        const CLOUDBASE_ENV = 'bomo-esports-6ggr8crv76ea333e';
        
        // 初始化 CloudBase
        let app = null;
        let db = null;
        let auth = null;
        
        // 内存缓存（减少数据库读取）
        let cache = {
            users: [],
            performances: [],
            lastFetch: 0
        };
        
        let currentUser = null;

        // 初始化
        async function initCloudBase() {
            try {
                app = cloudbase.init({
                    env: CLOUDBASE_ENV
                });
                
                // 匿名登录
                await app.auth().anonymousAuthProvider().signIn();
                
                db = app.database();
                auth = app.auth();
                
                console.log('CloudBase 初始化成功');
                
                // 初始化老板账号
                await initBossAccount();
                
            } catch (err) {
                console.error('CloudBase 初始化失败:', err);
                showToast('连接服务器失败，请刷新重试', 'error');
            }
        }

        // 初始化老板账号
        async function initBossAccount() {
            try {
                const { data } = await db.collection('users').where({
                    account: 'BM888'
                }).get();
                
                if (data.length === 0) {
                    await db.collection('users').add({
                        account: 'BM888',
                        password: 'BM888',
                        role: 'boss',
                        nickname: '管理员',
                        createdAt: new Date(),
                        status: 1
                    });
                    console.log('老板账号创建成功');
                }
            } catch (err) {
                console.error('初始化老板账号失败:', err);
            }
        }

        // 生成ID
        function generateId() {
            return Date.now().toString(36) + Math.random().toString(36).substr(2);
        }

        // 获取所有数据（带缓存）
        async function fetchAllData(force = false) {
            const now = Date.now();
            if (!force && now - cache.lastFetch < 5000 && cache.users.length > 0) {
                return cache;
            }
            
            try {
                const [usersRes, perfRes] = await Promise.all([
                    db.collection('users').get(),
                    db.collection('performances').get()
                ]);
                
                cache = {
                    users: usersRes.data || [],
                    performances: perfRes.data || [],
                    lastFetch: now
                };
                
                return cache;
            } catch (err) {
                console.error('获取数据失败:', err);
                throw err;
            }
        }

        function showLogin() {
            document.getElementById('loginForm').classList.remove('hidden');
            document.getElementById('registerForm').classList.add('hidden');
        }

        function showRegister() {
            document.getElementById('loginForm').classList.add('hidden');
            document.getElementById('registerForm').classList.remove('hidden');
        }

        async function handleLogin() {
            const account = document.getElementById('loginAccount').value.trim();
            const password = document.getElementById('loginPassword').value;
            const btn = document.getElementById('loginBtn');
            
            if (!account || !password) {
                showToast('请填写完整信息', 'error');
                return;
            }

            btn.disabled = true;
            btn.innerHTML = '<span class="loading"></span>登录中...';

            try {
                const { data } = await db.collection('users').where({
                    account: account,
                    password: password
                }).get();

                if (data.length === 0) {
                    showToast('账号或密码错误', 'error');
                    btn.disabled = false;
                    btn.textContent = '登录';
                    return;
                }

                const user = data[0];
                
                if (user.status !== 1) {
                    showToast('账号已被禁用', 'error');
                    btn.disabled = false;
                    btn.textContent = '登录';
                    return;
                }

                currentUser = user;
                localStorage.setItem('currentUser', JSON.stringify(user));
                enterApp();
                
            } catch (err) {
                console.error('登录失败:', err);
                showToast('登录失败，请重试', 'error');
                btn.disabled = false;
                btn.textContent = '登录';
            }
        }

        async function handleRegister() {
            const account = document.getElementById('regAccount').value.trim();
            const password = document.getElementById('regPassword').value;
            const confirmPwd = document.getElementById('regConfirmPwd').value;
            const btn = document.getElementById('regBtn');

            if (!account || !password) {
                showToast('请填写完整信息', 'error');
                return;
            }

            if (password !== confirmPwd) {
                showToast('两次密码不一致', 'error');
                return;
            }

            if (account === 'BM888') {
                showToast('该账号已被保留', 'error');
                return;
            }

            btn.disabled = true;
            btn.innerHTML = '<span class="loading"></span>注册中...';

            try {
                const { data } = await db.collection('users').where({
                    account: account
                }).get();
                
                if (data.length > 0) {
                    showToast('该账号已存在', 'error');
                    btn.disabled = false;
                    btn.textContent = '注册';
                    return;
                }

                await db.collection('users').add({
                    account: account,
                    password: password,
                    role: 'employee',
                    nickname: account,
                    createdAt: new Date(),
                    status: 1
                });

                showToast('注册成功，请登录', 'success');
                showLogin();
                
                document.getElementById('regAccount').value = '';
                document.getElementById('regPassword').value = '';
                document.getElementById('regConfirmPwd').value = '';
                
            } catch (err) {
                console.error('注册失败:', err);
                showToast('注册失败，请重试', 'error');
            } finally {
                btn.disabled = false;
                btn.textContent = '注册';
            }
        }

        function logout() {
            currentUser = null;
            localStorage.removeItem('currentUser');
            document.getElementById('appContainer').style.display = 'none';
            document.getElementById('loginPage').style.display = 'flex';
            document.getElementById('employeeView').classList.add('hidden');
            document.getElementById('bossView').classList.add('hidden');
            document.getElementById('loginAccount').value = '';
            document.getElementById('loginPassword').value = '';
        }

        function enterApp() {
            document.getElementById('loginPage').style.display = 'none';
            document.getElementById('appContainer').style.display = 'block';
            document.getElementById('currentUser').textContent = `${currentUser.nickname} (${currentUser.role === 'boss' ? '老板' : '员工'})`;

            if (currentUser.role === 'boss') {
                document.getElementById('bossView').classList.remove('hidden');
                document.getElementById('pageTitle').textContent = '老板管理端';
                initBossView();
            } else {
                document.getElementById('employeeView').classList.remove('hidden');
                document.getElementById('pageTitle').textContent = '员工工作台';
                initEmployeeView();
            }
        }

        // ========== 员工端功能 ==========
        async function initEmployeeView() {
            document.getElementById('orderDate').valueAsDate = new Date();
            await loadEmployeeStats();
            await checkOngoingOrders();
            await loadEmployeeHistory();
        }

        async function loadEmployeeStats() {
            try {
                const { performances } = await fetchAllData();
                const now = new Date();
                const currentMonth = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;
                
                const myRecords = performances.filter(p => p.employeeId === currentUser._id || p.employeeId === currentUser.id);
                const monthlyCompleted = myRecords.filter(p => 
                    p.status === 1 && p.settledMonth === currentMonth
                );
                
                const monthlyAmount = monthlyCompleted.reduce((sum, p) => sum + (p.amount || 0), 0);
                const pendingCount = myRecords.filter(p => p.status === 0).length;
                const completedCount = monthlyCompleted.length;
                const totalCount = myRecords.length;

                document.getElementById('empMonthlyAmount').textContent = `¥${monthlyAmount.toFixed(2)}`;
                document.getElementById('empPendingCount').textContent = `${pendingCount}单`;
                document.getElementById('empCompletedCount').textContent = `${completedCount}单`;
                document.getElementById('empTotalCount').textContent = `${totalCount}单`;
            } catch (err) {
                console.error('加载统计失败:', err);
            }
        }

        async function checkOngoingOrders() {
            try {
                const { performances } = await fetchAllData();
                const ongoingOrders = performances.filter(p => 
                    (p.employeeId === currentUser._id || p.employeeId === currentUser.id) && p.status === 0
                ).sort((a, b) => new Date(b.startTime) - new Date(a.startTime));

                const ongoingSection = document.getElementById('ongoingSection');
                const ongoingList = document.getElementById('ongoingList');

                if (ongoingOrders.length === 0) {
                    ongoingSection.classList.add('hidden');
                    return;
                }

                ongoingSection.classList.remove('hidden');
                
                ongoingList.innerHTML = ongoingOrders.map(order => {
                    const startTime = new Date(order.startTime);
                    const orderId = order._id || order.id;
                    return `
                    <div class="ongoing-order">
                        <div class="ongoing-header">
                            <div class="ongoing-title">
                                <div class="pulse"></div>
                                订单 #${orderId.substr(-6)}
                            </div>
                            <span class="tag tag-warning">进行中</span>
                        </div>
                        <div class="order-info">
                            <div class="info-item">
                                <label>开始时间</label>
                                <value>${startTime.toLocaleString()}</value>
                            </div>
                            <div class="info-item">
                                <label>打单金额</label>
                                <value style="color: var(--danger); font-size: 20px;">¥${order.amount}</value>
                            </div>
                            <div class="info-item">
                                <label>老板ID</label>
                                <value>${order.bossId}</value>
                            </div>
                            <div class="info-item">
                                <label>打手ID</label>
                                <value>${order.playerId || '-'}</value>
                            </div>
                            <div class="info-item">
                                <label>队友</label>
                                <value>${order.partner || '-'}</value>
                            </div>
                            ${order.remark ? `
                            <div class="info-item" style="grid-column: 1 / -1;">
                                <label>备注</label>
                                <value>${order.remark}</value>
                            </div>
                            ` : ''}
                        </div>
                        <div class="action-btns">
                            <button class="btn btn-primary" onclick="completeOrder('${orderId}')">完成订单</button>
                            <button class="btn btn-danger" onclick="cancelOrder('${orderId}')">取消订单</button>
                        </div>
                    </div>
                    `;
                }).join('');
            } catch (err) {
                console.error('加载进行中订单失败:', err);
            }
        }

        async function startOrder() {
            const date = document.getElementById('orderDate').value;
            const amount = parseFloat(document.getElementById('orderAmount').value);
            const partner = document.getElementById('orderPartner').value.trim();
            const playerId = document.getElementById('orderPlayerId').value.trim();
            const bossId = document.getElementById('orderBossId').value.trim();
            const remark = document.getElementById('orderRemark').value.trim();
            const btn = document.getElementById('startOrderBtn');

            if (!date || !amount || !bossId) {
                showToast('请填写日期、金额和老板ID', 'error');
                return;
            }

            if (isNaN(amount) || amount <= 0) {
                showToast('请输入有效的金额', 'error');
                return;
            }

            btn.disabled = true;
            btn.innerHTML = '<span class="loading"></span>提交中...';

            try {
                await db.collection('performances').add({
                    employeeId: currentUser._id || currentUser.id,
                    employeeAccount: currentUser.account,
                    date: date,
                    amount: amount,
                    partner: partner,
                    playerId: playerId,
                    bossId: bossId,
                    remark: remark,
                    status: 0,
                    startTime: new Date(),
                    createdAt: new Date(),
                    settledMonth: null
                });

                // 刷新缓存
                await fetchAllData(true);

                showToast('接单成功', 'success');
                
                document.getElementById('orderAmount').value = '';
                document.getElementById('orderPartner').value = '';
                document.getElementById('orderPlayerId').value = '';
                document.getElementById('orderBossId').value = '';
                document.getElementById('orderRemark').value = '';

                await checkOngoingOrders();
                await loadEmployeeStats();
                await loadEmployeeHistory();
                
            } catch (err) {
                console.error('接单失败:', err);
                showToast('接单失败，请重试', 'error');
            } finally {
                btn.disabled = false;
                btn.textContent = '开始接单';
            }
        }

        async function completeOrder(orderId) {
            try {
                const now = new Date();
                const yearMonth = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;
                
                await db.collection('performances').doc(orderId).update({
                    status: 1,
                    endTime: new Date(),
                    settledMonth: yearMonth
                });

                // 刷新缓存
                await fetchAllData(true);

                showToast('订单完成，绩效已入账', 'success');
                
                await checkOngoingOrders();
                await loadEmployeeStats();
                await loadEmployeeHistory();
            } catch (err) {
                console.error('完成订单失败:', err);
                showToast('操作失败，请重试', 'error');
            }
        }

        async function cancelOrder(orderId) {
            if (!confirm('确定要取消这个订单吗？')) return;

            try {
                await db.collection('performances').doc(orderId).remove();
                
                // 刷新缓存
                await fetchAllData(true);

                showToast('订单已取消', 'success');
                
                await checkOngoingOrders();
                await loadEmployeeStats();
                await loadEmployeeHistory();
            } catch (err) {
                console.error('取消订单失败:', err);
                showToast('操作失败，请重试', 'error');
            }
        }

        async function loadEmployeeHistory() {
            try {
                const { performances } = await fetchAllData();
                const myRecords = performances
                    .filter(p => p.employeeId === currentUser._id || p.employeeId === currentUser.id)
                    .sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))
                    .slice(0, 10);

                const tbody = document.getElementById('employeeHistory');
                const emptyDiv = document.getElementById('emptyHistory');

                if (myRecords.length === 0) {
                    tbody.innerHTML = '';
                    emptyDiv.classList.remove('hidden');
                    return;
                }

                emptyDiv.classList.add('hidden');
                tbody.innerHTML = myRecords.map(record => {
                    const recordId = record._id || record.id;
                    return `
                    <tr>
                        <td>${record.date}</td>
                        <td>¥${(record.amount || 0).toFixed(2)}</td>
                        <td>${record.bossId}</td>
                        <td>${getStatusTag(record.status)}</td>
                        <td>${record.settledMonth || '-'}</td>
                        <td>
                            ${record.status === 0 ? `
                                <button class="btn btn-small btn-success" onclick="completeOrder('${recordId}')">完成</button>
                                <button class="btn btn-small btn-danger" onclick="cancelOrder('${recordId}')">取消</button>
                            ` : '-'}
                        </td>
                    </tr>
                    `;
                }).join('');
            } catch (err) {
                console.error('加载历史记录失败:', err);
            }
        }

        // ========== 老板端功能 ==========
        async function initBossView() {
            await loadBossStats();
            await loadEmployeeList();
            await initFilterOptions();
            await loadAllRecords();
        }

        async function loadBossStats() {
            try {
                const { users, performances } = await fetchAllData();
                const now = new Date();
                const currentMonth = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;

                const employees = users.filter(u => u.role === 'employee');
                const monthlyCompleted = performances.filter(p => 
                    p.status === 1 && p.settledMonth === currentMonth
                );
                
                const monthlyTotal = monthlyCompleted.reduce((sum, p) => sum + (p.amount || 0), 0);
                const pendingTotal = performances.filter(p => p.status === 0).length;

                document.getElementById('bossTotalEmployees').textContent = `${employees.length}人`;
                document.getElementById('bossMonthlyTotal').textContent = `¥${monthlyTotal.toFixed(2)}`;
                document.getElementById('bossMonthlyCount').textContent = `${monthlyCompleted.length}单`;
                document.getElementById('bossPendingTotal').textContent = `${pendingTotal}单`;
            } catch (err) {
                console.error('加载老板统计失败:', err);
            }
        }

        async function loadEmployeeList() {
            try {
                const { users } = await fetchAllData();
                const employees = users.filter(u => u.role === 'employee');
                const container = document.getElementById('employeeList');
                const emptyDiv = document.getElementById('emptyEmployee');

                if (employees.length === 0) {
                    container.innerHTML = '';
                    emptyDiv.classList.remove('hidden');
                    return;
                }

                emptyDiv.classList.add('hidden');
                container.innerHTML = employees.map(emp => {
                    const empId = emp._id || emp.id;
                    return `
                    <div class="employee-item" onclick="showEmployeeDetail('${empId}')">
                        <div class="employee-info">
                            <h4>${emp.nickname}</h4>
                            <div class="meta">
                                账号: ${emp.account}
                                <span class="pwd">密码: ${emp.password}</span>
                                <br>
                                注册: ${new Date(emp.createdAt).toLocaleDateString()}
                            </div>
                        </div>
                        <div class="arrow">›</div>
                    </div>
                    `;
                }).join('');
            } catch (err) {
                console.error('加载员工列表失败:', err);
            }
        }

        async function initFilterOptions() {
            try {
                const { performances, users } = await fetchAllData();
                
                const monthSelect = document.getElementById('filterMonth');
                const months = new Set();
                const now = new Date();
                
                for (let i = 0; i < 12; i++) {
                    const d = new Date(now.getFullYear(), now.getMonth() - i, 1);
                    const ym = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`;
                    months.add(ym);
                }
                
                performances.forEach(p => {
                    if (p.settledMonth) months.add(p.settledMonth);
                });
                
                const sortedMonths = Array.from(months).sort().reverse();
                const currentMonth = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;
                
                monthSelect.innerHTML = sortedMonths.map(m => 
                    `<option value="${m}" ${m === currentMonth ? 'selected' : ''}>${m}</option>`
                ).join('');

                const empSelect = document.getElementById('filterEmployee');
                const employees = users.filter(u => u.role === 'employee');
                empSelect.innerHTML = '<option value="">所有员工</option>' + 
                    employees.map(e => `<option value="${e._id || e.id}">${e.account}</option>`).join('');
            } catch (err) {
                console.error('初始化筛选器失败:', err);
            }
        }

        async function loadAllRecords() {
            await filterRecords();
        }

        async function filterRecords() {
            try {
                const month = document.getElementById('filterMonth').value;
                const employeeId = document.getElementById('filterEmployee').value;
                const status = document.getElementById('filterStatus').value;

                let { performances } = await fetchAllData();
                
                if (month) {
                    performances = performances.filter(p => 
                        p.settledMonth === month || (p.status === 0 && !p.settledMonth)
                    );
                }
                if (employeeId) {
                    performances = performances.filter(p => 
                        p.employeeId === employeeId || p.employeeId === employeeId
                    );
                }
                if (status !== '') {
                    performances = performances.filter(p => p.status === parseInt(status));
                }

                performances.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));

                const tbody = document.getElementById('allRecords');
                if (performances.length === 0) {
                    tbody.innerHTML = '<tr><td colspan="7" style="text-align: center; padding: 40px; color: #999;">暂无记录</td></tr>';
                    return;
                }

                tbody.innerHTML = performances.map(p => `
                    <tr>
                        <td>${p.employeeAccount}</td>
                        <td>${p.date}</td>
                        <td>¥${(p.amount || 0).toFixed(2)}</td>
                        <td>${p.bossId}</td>
                        <td>${p.playerId || '-'}</td>
                        <td>${getStatusTag(p.status)}</td>
                        <td>${p.settledMonth || '-'}</td>
                    </tr>
                `).join('');
            } catch (err) {
                console.error('筛选记录失败:', err);
            }
        }

        async function showEmployeeDetail(employeeId) {
            try {
                const { users, performances } = await fetchAllData();
                const employee = users.find(u => (u._id || u.id) === employeeId);
                
                if (!employee) return;

                const now = new Date();
                const currentMonth = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;
                
                const empRecords = performances.filter(p => 
                    (p.employeeId === employeeId || p.employeeId === employeeId) && 
                    p.settledMonth === currentMonth && p.status === 1
                );
                
                const monthlyAmount = empRecords.reduce((sum, p) => sum + (p.amount || 0), 0);
                
                document.getElementById('modalTitle').textContent = `${employee.account} 的绩效详情`;
                document.getElementById('modalMonthly').textContent = `¥${monthlyAmount.toFixed(2)}`;
                document.getElementById('modalCount').textContent = `${empRecords.length}单`;
                
                const allEmpRecords = performances
                    .filter(p => p.employeeId === employeeId || p.employeeId === employeeId)
                    .sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
                
                document.getElementById('modalRecords').innerHTML = allEmpRecords.map(p => `
                    <tr>
                        <td>${p.date}</td>
                        <td>¥${(p.amount || 0).toFixed(2)}</td>
                        <td>${p.bossId}</td>
                        <td>${getStatusTag(p.status)}</td>
                    </tr>
                `).join('') || '<tr><td colspan="4" style="text-align: center; padding: 20px;">暂无记录</td></tr>';
                
                document.getElementById('employeeModal').classList.add('show');
            } catch (err) {
                console.error('加载员工详情失败:', err);
            }
        }

        function closeModal() {
            document.getElementById('employeeModal').classList.remove('show');
        }

        function getStatusTag(status) {
            if (status === 0) return '<span class="tag tag-warning">进行中</span>';
            if (status === 1) return '<span class="tag tag-success">已完成</span>';
            return '<span class="tag tag-danger">已取消</span>';
        }

        function showToast(message, type = 'success') {
            const toast = document.getElementById('toast');
            const icon = document.getElementById('toastIcon');
            const msg = document.getElementById('toastMessage');
            
            toast.className = `toast ${type}`;
            icon.textContent = type === 'success' ? '✓' : '✕';
            msg.textContent = message;
            
            toast.classList.add('show');
            
            setTimeout(() => {
                toast.classList.remove('show');
            }, 3000);
        }

        document.getElementById('employeeModal').addEventListener('click', function(e) {
            if (e.target === this) closeModal();
        });

        // 页面加载时初始化
        window.onload = async function() {
            await initCloudBase();
            
            // 检查是否已登录
            const savedUser = localStorage.getItem('currentUser');
            if (savedUser) {
                currentUser = JSON.parse(savedUser);
                enterApp();
            }
        };
    </script>
</body>
</html>
