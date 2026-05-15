```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BizFlow - Full Functional CRM</title>
    <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800&family=DM+Sans:wght@300;400;500;600&family=Sarabun:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        :root {
            /* Theme Colors - Midnight & Sky Blue */
            --bg: #09090b; --surface: #13141a; --card: #1c1d26; --border: #2f3342;
            --accent: #0ea5e9; --accentSoft: #0ea5e920; --accentHover: #38bdf8;
            --green: #10b981; --greenSoft: #10b98118;
            --yellow: #f59e0b; --yellowSoft: #f59e0b18;
            --red: #f43f5e; --redSoft: #f43f5e18;
            --text: #f8fafc; --muted: #94a3b8; --subtle: #334155;
        }

        * { margin:0; padding:0; box-sizing:border-box; }
        body { background:var(--bg); color:var(--text); font-family:'DM Sans', 'Sarabun', sans-serif; }
        ::-webkit-scrollbar { width:6px; height:6px; }
        ::-webkit-scrollbar-track { background:var(--surface); }
        ::-webkit-scrollbar-thumb { background:var(--border); border-radius:3px; }

        /* App Layout */
        .app-container { display:flex; height:100vh; overflow:hidden; }
        .sidebar { width:220px; min-width:220px; background:var(--surface); border-right:1px solid var(--border); display:flex; flex-direction:column; z-index:10; }
        .sidebar-logo { padding:24px 20px 20px; border-bottom:1px solid var(--border); }
        .logo-mark { font-family:'Syne', sans-serif; font-weight:800; font-size:20px; background:linear-gradient(135deg, #0ea5e9, #6366f1); -webkit-background-clip:text; -webkit-text-fill-color:transparent; }
        .logo-sub { font-size:10px; color:var(--muted); letter-spacing:2px; text-transform:uppercase; margin-top:2px; }
        
        .nav-list { padding:12px 0; flex:1; overflow-y:auto; }
        .nav-item { display:flex; align-items:center; gap:10px; padding:10px 20px; cursor:pointer; font-size:13px; color:var(--muted); transition:all .15s; border-left:2px solid transparent; user-select:none; }
        .nav-item:hover { color:var(--text); background:var(--card); }
        .nav-item.active { color:var(--accentHover); background:var(--accentSoft); border-left-color:var(--accent); font-weight:500; }
        .nav-icon { font-size:14px; opacity:.7; }
        .notif-dot { width:6px; height:6px; border-radius:50%; background:var(--red); display:inline-block; margin-left:4px; }
        
        .sidebar-footer { padding:16px 20px; border-top:1px solid var(--border); display:flex; align-items:center; gap:10px; }
        .avatar { width:32px; height:32px; border-radius:8px; background:linear-gradient(135deg, var(--accent), #6366f1); display:flex; align-items:center; justify-content:center; font-size:13px; font-weight:700; color:#fff; font-family:'Syne', sans-serif; }
        .user-info { flex:1; }
        .user-name { font-size:12px; font-weight:600; color:var(--text); }
        .user-role { font-size:10px; color:var(--muted); }

        .main-view { flex:1; display:flex; flex-direction:column; overflow:hidden; }
        .topbar { height:56px; min-height:56px; background:var(--surface); border-bottom:1px solid var(--border); display:flex; align-items:center; justify-content:space-between; padding:0 28px; gap:16px; }
        .page-title { font-family:'Syne', sans-serif; font-size:16px; font-weight:700; }
        .content { flex:1; overflow-y:auto; padding:24px 28px; }

        /* UI Components */
        .btn { display:inline-flex; align-items:center; justify-content:center; gap:6px; padding:7px 14px; border-radius:8px; border:none; font-size:12px; font-weight:500; cursor:pointer; transition:all .15s; font-family:inherit; }
        .btn-primary { background:var(--accent); color:#fff; }
        .btn-primary:hover { background:var(--accentHover); }
        .btn-danger { background:var(--red); color:#fff; }
        .btn-ghost { background:transparent; color:var(--muted); border:1px solid var(--border); }
        .btn-ghost:hover { color:var(--text); border-color:var(--muted); }
        
        .card { background:var(--card); border:1px solid var(--border); border-radius:12px; padding:20px; margin-bottom:20px; transition:border-color .2s; }
        .card:hover { border-color:var(--subtle); }
        .grid-4 { display:grid; grid-template-columns:repeat(4,1fr); gap:16px; margin-bottom:24px; }
        .grid-2 { display:grid; grid-template-columns:1fr 1fr; gap:16px; margin-bottom:24px; }
        .grid-3 { display:grid; grid-template-columns:repeat(3,1fr); gap:16px; margin-bottom:24px; }
        
        .section-title { font-family:'Syne', sans-serif; font-size:14px; font-weight:600; color:var(--text); margin-bottom:16px; display:block; }
        
        /* Tables & Forms */
        .form-group { margin-bottom:16px; display:flex; flex-direction:column; gap:6px; }
        .form-group label { font-size:11px; color:var(--muted); text-transform:uppercase; letter-spacing:.8px; }
        .form-control { width:100%; background:var(--surface); border:1px solid var(--border); border-radius:8px; padding:9px 12px; color:var(--text); font-family:inherit; font-size:13px; outline:none; transition:border-color .15s; }
        .form-control:focus { border-color:var(--accent); }
        
        .table-wrap { background:var(--card); border:1px solid var(--border); border-radius:12px; overflow:hidden; margin-bottom:24px; }
        .table-header { display:flex; align-items:center; justify-content:space-between; padding:16px 20px; border-bottom:1px solid var(--border); }
        table { width:100%; border-collapse:collapse; }
        th { text-align:left; padding:10px 20px; font-size:10px; text-transform:uppercase; letter-spacing:1px; color:var(--muted); border-bottom:1px solid var(--border); font-weight:500; }
        td { padding:12px 20px; font-size:13px; border-bottom:1px solid var(--border); }
        tr:last-child td { border-bottom:none; }
        tr:hover td { background:var(--surface); }

        .badge { display:inline-flex; align-items:center; gap:4px; padding:3px 8px; border-radius:5px; font-size:10px; font-weight:600; letter-spacing:.4px; }
        .bg-green { background:var(--greenSoft); color:var(--green); }
        .bg-yellow { background:var(--yellowSoft); color:var(--yellow); }
        .bg-red { background:var(--redSoft); color:var(--red); }
        .bg-blue { background:var(--accentSoft); color:var(--accentHover); }
        .bg-gray { background:var(--subtle); color:var(--muted); }

        /* Specific UI Elements */
        .kpi-label { font-size:11px; color:var(--muted); text-transform:uppercase; letter-spacing:1px; margin-bottom:8px; }
        .kpi-value { font-family:'Syne', sans-serif; font-size:28px; font-weight:700; color:var(--text); line-height:1; }
        .kpi-icon { width:36px; height:36px; border-radius:9px; display:flex; align-items:center; justify-content:center; font-size:16px; margin-bottom:12px; }
        
        .chart-bars { display:flex; align-items:flex-end; gap:6px; height:80px; padding-top:8px; }
        .bar-col { flex:1; display:flex; flex-direction:column; align-items:center; gap:4px; }
        .bar { width:100%; border-radius:4px 4px 0 0; background:rgba(14, 165, 233, 0.4); cursor:pointer; transition:background .2s; }
        .bar:hover, .bar.active { background:var(--accent); }
        .bar-label { font-size:9px; color:var(--muted); }

        .donut-wrap { display:flex; align-items:center; gap:20px; }
        .donut-legend { display:flex; flex-direction:column; gap:8px; }
        .legend-item { display:flex; align-items:center; gap:8px; font-size:12px; color:var(--muted); }
        .legend-dot { width:8px; height:8px; border-radius:50%; flex-shrink:0; }

        .activity-item { display:flex; align-items:flex-start; gap:12px; padding:12px 0; border-bottom:1px solid var(--border); }
        .activity-item:last-child { border-bottom:none; }
        .activity-dot { width:8px; height:8px; border-radius:50%; margin-top:5px; flex-shrink:0; }

        .chat-bubble { background:var(--surface); border-radius:12px 12px 12px 0; padding:10px 14px; font-size:12px; color:var(--text); margin-bottom:8px; max-width:80%; line-height:1.5; border:1px solid var(--border); }
        .chat-bubble.right { background:var(--accentSoft); border-color:var(--accentHover); border-radius:12px 12px 0 12px; margin-left:auto; color:var(--accentHover); }

        .empty { text-align:center; padding:40px 20px; color:var(--muted); font-size:13px; }
        .empty-icon { font-size:32px; margin-bottom:12px; opacity:.4; }

        /* Modal & Toasts */
        .modal-overlay { position:fixed; top:0; left:0; right:0; bottom:0; background:rgba(0,0,0,0.6); display:none; align-items:center; justify-content:center; z-index:100; backdrop-filter:blur(2px); }
        .modal-overlay.active { display:flex; animation:fadeIn 0.2s ease; }
        .modal-box { background:var(--card); border:1px solid var(--border); border-radius:12px; width:100%; max-width:500px; padding:24px; box-shadow:0 10px 25px rgba(0,0,0,0.5); }
        .modal-header { display:flex; justify-content:space-between; align-items:center; margin-bottom:20px; font-size:16px; font-weight:600; font-family:'Syne', sans-serif;}
        .modal-close { cursor:pointer; color:var(--muted); font-size:20px; background:none; border:none; }

        .toast-container { position:fixed; bottom:24px; right:24px; z-index:1000; display:flex; flex-direction:column; gap:10px; }
        .toast { background:var(--surface); border-left:4px solid var(--green); padding:16px 20px; border-radius:8px; box-shadow:0 5px 15px rgba(0,0,0,0.3); display:flex; align-items:center; gap:12px; animation:slideIn 0.3s ease; color:var(--text); font-size:13px; }
        
        @keyframes fadeIn { from{opacity:0;} to{opacity:1;} }
        @keyframes slideIn { from{transform:translateX(100%); opacity:0;} to{transform:translateX(0); opacity:1;} }
        .fade-up { animation:fadeUp .3s ease both; }
        @keyframes fadeUp { from { opacity:0; transform:translateY(12px); } to { opacity:1; transform:translateY(0); } }

        /* PRINT STYLES */
        @media print {
            body * { visibility: hidden; }
            #print-area, #print-area * { visibility: visible; }
            #print-area { position: absolute; left: 0; top: 0; width: 100%; background: #fff; color: #000; padding: 20px; font-family: 'Sarabun', sans-serif; }
            .print-header { display: flex; justify-content: space-between; border-bottom: 2px solid #000; padding-bottom: 20px; margin-bottom: 20px; }
            .print-table th { background: #f0f0f0 !important; color: #000; border: 1px solid #ddd; }
            .print-table td { border: 1px solid #ddd; color: #000; }
            .print-totals { float: right; width: 300px; margin-top: 20px; }
            .print-totals .row { display: flex; justify-content: space-between; padding: 5px 0; }
        }
    </style>
</head>
<body>

<div class="app-container">
    <!-- SIDEBAR -->
    <nav class="sidebar">
        <div class="sidebar-logo">
            <div class="logo-mark">BizFlow</div>
            <div class="logo-sub">Pro Accounting</div>
        </div>
        <div class="nav-list" id="nav"></div>
        <div class="sidebar-footer">
            <div class="avatar">T</div>
            <div class="user-info">
                <div class="user-name" id="display-user-name">Toei</div>
                <div class="user-role">Company Owner</div>
            </div>
        </div>
    </nav>

    <!-- MAIN -->
    <div class="main-view">
        <div class="topbar">
            <div class="page-title" id="page-title">Dashboard</div>
            <div style="display:flex; gap:12px; align-items:center;">
                <div style="display:flex; align-items:center; gap:8px; background:var(--card); border:1px solid var(--border); border-radius:8px; padding:6px 12px;">
                    <span style="color:var(--muted); font-size:12px;">⌕</span>
                    <input placeholder="ค้นหา..." style="background:none; border:none; outline:none; color:var(--text); font-size:12px; width:150px; font-family:inherit;">
                </div>
                <button class="btn btn-ghost" style="font-size:16px; padding:6px 10px;">🔔</button>
                <button class="btn btn-primary" onclick="setPage('invoice-create')">+ สร้างเอกสาร</button>
            </div>
        </div>
        <div class="content" id="content"></div>
    </div>
</div>

<!-- MODAL -->
<div class="modal-overlay" id="modal">
    <div class="modal-box" id="modal-box"></div>
</div>

<!-- PRINT AREA -->
<div id="print-area" style="display:none;"></div>

<!-- TOASTS -->
<div class="toast-container" id="toasts"></div>

<script>
/* ==========================================
   1. DATABASE & NAVIGATION SETUP
   ========================================== */
const NAV_ITEMS = [
    { id: "dashboard", icon: "◈", label: "Dashboard" },
    { id: "customers", icon: "◉", label: "ลูกค้า" },
    { id: "products", icon: "⬡", label: "สินค้า/บริการ" },
    { id: "quotations", icon: "◧", label: "ใบเสนอราคา" },
    { id: "invoices", icon: "◨", label: "ใบแจ้งหนี้", notif: true },
    { id: "receipts", icon: "◩", label: "ใบเสร็จ" },
    { id: "payments", icon: "◎", label: "ชำระเงิน" },
    { id: "reports", icon: "▦", label: "รายงาน" },
    { id: "line", icon: "◬", label: "LINE OA" },
    { id: "settings", icon: "⚙", label: "ตั้งค่า" }
];

const PAGE_TITLES = { 
    dashboard:"Overview Dashboard", customers:"ฐานข้อมูลลูกค้า (CRM)", products:"สินค้า & บริการ", 
    quotations:"ใบเสนอราคา (Quotations)", invoices:"ใบแจ้งหนี้ (Invoices)", receipts:"ใบเสร็จรับเงิน (Receipts)", 
    payments:"บันทึกการชำระเงิน", reports:"รายงานและสถิติ", line:"LINE OA Automation", settings:"ตั้งค่าระบบ" 
};

// Initial Functional Data
const defaultData = {
    settings: { companyName: "บริษัท ของฉัน จำกัด", taxId: "0105555555555", address: "กรุงเทพมหานคร" },
    customers: [
        { id: "C001", name: "บจก. เทค อินโนเวชั่น", email: "contact@tech.co.th", taxId: "0105512345678", phone: "02-111-2222" },
        { id: "C002", name: "ร้านคาเฟ่ สุขใจ", email: "hello@cafe.com", taxId: "1105512345678", phone: "081-222-3333" }
    ],
    products: [
        { id: "P001", name: "ค่าบริการออกแบบเว็บไซต์", price: 25000 },
        { id: "P002", name: "ค่าบริการดูแลระบบ (รายเดือน)", price: 5000 }
    ],
    invoices: [
        { id: "INV-2024-001", customerId: "C001", date: "2024-05-10", due: "2024-05-25", items: [{productId:"P001", name:"ค่าบริการออกแบบเว็บไซต์", qty:1, price:25000}], subtotal: 25000, vat: 1750, total: 26750, status: "paid" }
    ]
};

let DB = JSON.parse(localStorage.getItem('bizflow_db'));
if (!DB || !DB.customers) { DB = defaultData; saveDB(); }

// Utility Functions
function saveDB() { localStorage.setItem('bizflow_db', JSON.stringify(DB)); }
function formatMoney(num) { return "฿" + Number(num).toLocaleString('en-US', {minimumFractionDigits:2}); }
function generateId(prefix) { return prefix + Date.now().toString().slice(-6); }
function showToast(msg) {
    const box = document.getElementById('toasts');
    const t = document.createElement('div');
    t.className = 'toast'; t.innerHTML = `✅ <span>${msg}</span>`;
    box.appendChild(t);
    setTimeout(() => { t.style.opacity='0'; setTimeout(()=>t.remove(),300); }, 3000);
}
function getStatusBadge(s) {
    const map = { paid: ["bg-green","ชำระแล้ว"], unpaid: ["bg-yellow","รอชำระ"], overdue: ["bg-red","เกินกำหนด"], draft: ["bg-gray","ร่าง"] };
    const [cls, label] = map[s] || ["bg-gray", s];
    return `<span class="badge ${cls}">${label}</span>`;
}

// Router
let currentPage = 'dashboard';
function setPage(pageId) {
    currentPage = pageId;
    renderSidebar();
    document.getElementById('page-title').innerText = PAGE_TITLES[pageId] || (pageId === 'invoice-create' ? 'สร้างใบแจ้งหนี้ใหม่' : '');
    const content = document.getElementById('content');
    
    // Switch logic
    if(pageId === 'dashboard') content.innerHTML = renderDashboard();
    else if(pageId === 'customers') content.innerHTML = renderCustomers();
    else if(pageId === 'products') content.innerHTML = renderProducts();
    else if(pageId === 'invoices') content.innerHTML = renderInvoices();
    else if(pageId === 'invoice-create') content.innerHTML = renderInvoiceCreate();
    else if(pageId === 'reports') content.innerHTML = renderReports();
    else if(pageId === 'line') content.innerHTML = renderLineOA();
    else if(pageId === 'settings') content.innerHTML = renderSettings();
    else content.innerHTML = renderPlaceholder(pageId); // For quotations, receipts, payments
}

function renderSidebar() {
    const html = NAV_ITEMS.map(n => `
        <div class="nav-item ${currentPage === n.id ? 'active' : ''}" onclick="setPage('${n.id}')">
            <span class="nav-icon">${n.icon}</span>
            <span>${n.label}</span>
            ${n.notif ? '<span class="notif-dot"></span>' : ''}
        </div>
    `).join('');
    document.getElementById('nav').innerHTML = html;
    document.getElementById('display-user-name').innerText = DB.settings.companyName;
}

/* ==========================================
   2. PAGE RENDERERS
   ========================================== */

// --- 1. DASHBOARD ---
function renderDashboard() {
    let totalRev = DB.invoices.filter(i=>i.status==='paid').reduce((sum,i)=>sum+i.total, 0);
    let totalPending = DB.invoices.filter(i=>i.status==='unpaid').reduce((sum,i)=>sum+i.total, 0);
    
    const barData = [55,72,48,88,65,92,78,84,70,95,68,85];
    const months = ["ม.ค.","ก.พ.","มี.ค.","เม.ย.","พ.ค.","มิ.ย.","ก.ค.","ส.ค.","ก.ย.","ต.ค.","พ.ย.","ธ.ค."];
    const barsHtml = barData.map((v, i) => `
        <div class="bar-col">
            <div class="bar ${i === 10 ? 'active' : ''}" style="height:${v}%"></div>
            <span class="bar-label">${months[i]}</span>
        </div>
    `).join('');

    const recentInvoices = [...DB.invoices].reverse().slice(0,4).map(inv => {
        const cus = DB.customers.find(c=>c.id===inv.customerId) || {name:'Unknown'};
        return `<tr>
            <td style="color:var(--accent); font-weight:500">${inv.id}</td>
            <td style="color:var(--muted); font-size:12px">${cus.name}</td>
            <td style="font-weight:600">${formatMoney(inv.total)}</td>
            <td>${getStatusBadge(inv.status)}</td>
        </tr>`;
    }).join('') || `<tr><td colspan="4" class="empty-state">ยังไม่มีข้อมูล</td></tr>`;

    return `
        <div class="grid-4 fade-up">
            <div class="card" style="margin-bottom:0">
                <div class="kpi-icon" style="background:var(--accentSoft); color:var(--accent)">◈</div>
                <div class="kpi-label">รายได้ (Paid)</div>
                <div class="kpi-value">${formatMoney(totalRev)}</div>
            </div>
            <div class="card" style="margin-bottom:0">
                <div class="kpi-icon" style="background:var(--yellowSoft); color:var(--yellow)">◨</div>
                <div class="kpi-label">รอรับชำระ (Pending)</div>
                <div class="kpi-value">${formatMoney(totalPending)}</div>
            </div>
            <div class="card" style="margin-bottom:0">
                <div class="kpi-icon" style="background:var(--greenSoft); color:var(--green)">◉</div>
                <div class="kpi-label">ลูกค้าทั้งหมด</div>
                <div class="kpi-value">${DB.customers.length} <span style="font-size:12px; font-weight:normal; color:var(--muted)">ราย</span></div>
            </div>
            <div class="card" style="margin-bottom:0">
                <div class="kpi-icon" style="background:#a78bfa18; color:#a78bfa">◧</div>
                <div class="kpi-label">เอกสารทั้งหมด</div>
                <div class="kpi-value">${DB.invoices.length} <span style="font-size:12px; font-weight:normal; color:var(--muted)">ใบ</span></div>
            </div>
        </div>

        <div class="grid-2 fade-up" style="animation-delay:0.1s">
            <div class="card">
                <span class="section-title">สถิติรายได้รายเดือน</span>
                <div class="chart-bars">${barsHtml}</div>
            </div>
            <div class="card">
                <span class="section-title">สถานะเอกสาร</span>
                <div class="donut-wrap">
                    <svg width="90" height="90" viewBox="0 0 90 90">
                        <circle cx="45" cy="45" r="35" fill="none" stroke="var(--border)" stroke-width="10"/>
                        <circle cx="45" cy="45" r="35" fill="none" stroke="var(--green)" stroke-width="10" stroke-dasharray="88 132" stroke-dashoffset="0" stroke-linecap="round"/>
                        <circle cx="45" cy="45" r="35" fill="none" stroke="var(--yellow)" stroke-width="10" stroke-dasharray="55 165" stroke-dashoffset="-88" stroke-linecap="round"/>
                        <text x="45" y="49" text-anchor="middle" fill="var(--text)" font-size="14" font-weight="700" font-family="Syne">${DB.invoices.length}</text>
                    </svg>
                    <div class="donut-legend">
                        <div class="legend-item"><div class="legend-dot" style="background:var(--green)"></div><span>ชำระแล้ว</span><span style="color:var(--text); font-weight:600; margin-left:auto">${DB.invoices.filter(i=>i.status==='paid').length}</span></div>
                        <div class="legend-item"><div class="legend-dot" style="background:var(--yellow)"></div><span>รอชำระ</span><span style="color:var(--text); font-weight:600; margin-left:auto">${DB.invoices.filter(i=>i.status==='unpaid').length}</span></div>
                    </div>
                </div>
            </div>
        </div>

        <div class="grid-2 fade-up" style="animation-delay:0.2s">
            <div class="table-wrap" style="margin-bottom:0">
                <div class="table-header">
                    <span class="section-title" style="margin:0">ใบแจ้งหนี้ล่าสุด</span>
                    <button class="btn btn-ghost" onclick="setPage('invoices')">ดูทั้งหมด</button>
                </div>
                <table>
                    <thead><tr><th>เลขที่</th><th>ลูกค้า</th><th>ยอด</th><th>สถานะ</th></tr></thead>
                    <tbody>${recentInvoices}</tbody>
                </table>
            </div>
            <div class="card" style="margin-bottom:0">
                <span class="section-title">กิจกรรมระบบ (Mock)</span>
                <div class="activity-item"><div class="activity-dot" style="background:var(--green)"></div><div><div style="font-size:12px; color:var(--text);">ได้รับชำระเงินจาก บจก. เทค อินโนเวชั่น</div><div style="font-size:10px; color:var(--muted); margin-top:2px;">5 นาทีที่แล้ว</div></div></div>
                <div class="activity-item"><div class="activity-dot" style="background:var(--accent)"></div><div><div style="font-size:12px; color:var(--text);">สร้างใบเสนอราคา QT-2024-001 ใหม่</div><div style="font-size:10px; color:var(--muted); margin-top:2px;">30 นาทีที่แล้ว</div></div></div>
            </div>
        </div>
    `;
}

// --- 2. CUSTOMERS ---
function renderCustomers() {
    return `
        <div class="card fade-up">
            <div style="display:flex; justify-content:space-between; margin-bottom:20px;">
                <span class="section-title" style="margin:0">รายชื่อลูกค้าทั้งหมด</span>
                <button class="btn btn-primary" onclick="openCustomerModal()">+ เพิ่มลูกค้าใหม่</button>
            </div>
            <table>
                <thead><tr><th>ชื่อลูกค้า/บริษัท</th><th>เบอร์โทร</th><th>อีเมล</th><th>เลขผู้เสียภาษี</th><th>จัดการ</th></tr></thead>
                <tbody>
                    ${DB.customers.map(c => `
                        <tr>
                            <td style="font-weight:500;">${c.name}</td>
                            <td>${c.phone||'-'}</td>
                            <td>${c.email||'-'}</td>
                            <td style="color:var(--muted)">${c.taxId||'-'}</td>
                            <td><button class="btn btn-ghost" onclick="deleteCustomer('${c.id}')">ลบ</button></td>
                        </tr>
                    `).join('') || `<tr><td colspan="5" class="empty-state">ยังไม่มีข้อมูลลูกค้า</td></tr>`}
                </tbody>
            </table>
        </div>
    `;
}

// --- 3. PRODUCTS ---
function renderProducts() {
    return `
        <div class="card fade-up">
            <div style="display:flex; justify-content:space-between; margin-bottom:20px;">
                <span class="section-title" style="margin:0">แคตตาล็อกสินค้า / บริการ</span>
                <button class="btn btn-primary" onclick="openProductModal()">+ เพิ่มสินค้าใหม่</button>
            </div>
            <table>
                <thead><tr><th>รหัส</th><th>ชื่อสินค้า/บริการ</th><th>ราคาเริ่มต้น</th><th>จัดการ</th></tr></thead>
                <tbody>
                    ${DB.products.map(p => `
                        <tr>
                            <td style="color:var(--muted)">${p.id}</td>
                            <td>${p.name}</td>
                            <td style="font-weight:600;">${formatMoney(p.price)}</td>
                            <td><button class="btn btn-ghost" onclick="deleteProduct('${p.id}')">ลบ</button></td>
                        </tr>
                    `).join('') || `<tr><td colspan="4" class="empty-state">ยังไม่มีข้อมูลสินค้า</td></tr>`}
                </tbody>
            </table>
        </div>
    `;
}

// --- 4. INVOICES ---
function renderInvoices() {
    return `
        <div class="card fade-up">
            <div style="display:flex; justify-content:space-between; margin-bottom:20px;">
                <span class="section-title" style="margin:0">ประวัติเอกสารใบแจ้งหนี้</span>
                <button class="btn btn-primary" onclick="setPage('invoice-create')">+ สร้างเอกสาร</button>
            </div>
            <table>
                <thead><tr><th>เลขที่เอกสาร</th><th>ลูกค้า</th><th>วันที่ออก</th><th>ยอดรวม</th><th>สถานะ</th><th>Actions</th></tr></thead>
                <tbody>
                    ${[...DB.invoices].reverse().map(inv => {
                        const cus = DB.customers.find(c=>c.id===inv.customerId) || {name:'Unknown'};
                        return `
                        <tr>
                            <td style="color:var(--accent); font-weight:600;">${inv.id}</td>
                            <td>${cus.name}</td>
                            <td style="color:var(--muted); font-size:12px;">${inv.date}</td>
                            <td style="font-weight:600;">${formatMoney(inv.total)}</td>
                            <td>${getStatusBadge(inv.status)}</td>
                            <td>
                                <div style="display:flex; gap:6px;">
                                    ${inv.status === 'unpaid' ? `<button class="btn btn-ghost" style="padding:4px 8px; font-size:11px;" onclick="markPaid('${inv.id}')">รับชำระ</button>` : ''}
                                    <button class="btn btn-ghost" style="padding:4px 8px; font-size:11px;" onclick="printInvoice('${inv.id}')">PDF</button>
                                    <button class="btn btn-danger" style="padding:4px 8px; font-size:11px;" onclick="deleteInvoice('${inv.id}')">✕</button>
                                </div>
                            </td>
                        </tr>`;
                    }).join('') || `<tr><td colspan="6" class="empty-state">ยังไม่มีเอกสาร</td></tr>`}
                </tbody>
            </table>
        </div>
    `;
}

// --- 4.1 CREATE INVOICE FLOW ---
let currentDraftItems = [];
function renderInvoiceCreate() {
    currentDraftItems = [{ productId:"", name:"", qty:1, price:0 }];
    const today = new Date().toISOString().split('T')[0];
    const cusOptions = DB.customers.map(c=>`<option value="${c.id}">${c.name}</option>`).join('');
    
    return `
        <div class="card fade-up" style="border-top:4px solid var(--accent)">
            <div class="grid-2" style="margin-bottom:24px;">
                <div class="form-group"><label>ลูกค้า (เลือกลูกค้าจากระบบ)</label><select id="inv-cus" class="form-control"><option value="">-- เลือกลูกค้า --</option>${cusOptions}</select></div>
                <div class="form-group"><label>เลขที่เอกสาร</label><input class="form-control" value="สร้างอัตโนมัติเมื่อบันทึก" disabled style="opacity:0.6"></div>
                <div class="form-group"><label>วันที่ออก</label><input id="inv-date" type="date" class="form-control" value="${today}"></div>
                <div class="form-group"><label>ครบกำหนดชำระ</label><input id="inv-due" type="date" class="form-control" value="${today}"></div>
            </div>

            <div style="margin-bottom:16px;">
                <span class="section-title">รายการสินค้า</span>
                <div id="inv-items-container">${renderDraftItems()}</div>
                <button class="btn btn-ghost" style="margin-top:10px;" onclick="addDraftItem()">+ เพิ่มรายการ</button>
            </div>

            <div style="border-top:1px solid var(--border); padding-top:20px; display:flex; justify-content:flex-end;">
                <div style="width:300px;" id="inv-totals"></div>
            </div>

            <div style="margin-top:24px; display:flex; gap:12px; justify-content:flex-end;">
                <button class="btn btn-ghost" onclick="setPage('invoices')">ยกเลิก</button>
                <button class="btn btn-primary" style="padding:10px 30px; font-size:14px;" onclick="saveNewInvoice()">บันทึกเอกสารและออกบิล</button>
            </div>
        </div>
    `;
}

function renderDraftItems() {
    setTimeout(updateDraftTotals, 10);
    return currentDraftItems.map((item, idx) => `
        <div style="display:flex; gap:10px; margin-bottom:10px; align-items:center;">
            <select class="form-control" style="flex:2" onchange="onSelectProduct(${idx}, this.value)">
                <option value="">-- ดึงจากระบบ --</option>
                ${DB.products.map(p=>`<option value="${p.id}" ${item.productId===p.id?'selected':''}>${p.name}</option>`).join('')}
            </select>
            <input type="text" class="form-control" style="flex:2" placeholder="รายละเอียด" value="${item.name}" onchange="currentDraftItems[${idx}].name=this.value">
            <input type="number" class="form-control" style="width:70px; text-align:center" value="${item.qty}" onchange="currentDraftItems[${idx}].qty=+this.value; renderDraftItemsUI()">
            <input type="number" class="form-control" style="width:100px; text-align:right" value="${item.price}" onchange="currentDraftItems[${idx}].price=+this.value; renderDraftItemsUI()">
            <div style="width:90px; text-align:right; font-weight:600;">${formatMoney(item.qty*item.price)}</div>
            <button class="btn btn-danger" style="padding:8px" onclick="removeDraftItem(${idx})">✕</button>
        </div>
    `).join('');
}
function renderDraftItemsUI() { document.getElementById('inv-items-container').innerHTML = renderDraftItems(); }
function addDraftItem() { currentDraftItems.push({ productId:"", name:"", qty:1, price:0 }); renderDraftItemsUI(); }
function removeDraftItem(idx) { currentDraftItems.splice(idx, 1); renderDraftItemsUI(); }
function onSelectProduct(idx, pId) {
    const p = DB.products.find(x=>x.id===pId);
    if(p) { currentDraftItems[idx].productId = p.id; currentDraftItems[idx].name = p.name; currentDraftItems[idx].price = p.price; renderDraftItemsUI(); }
}
function updateDraftTotals() {
    const subtotal = currentDraftItems.reduce((s,i)=>s+(i.qty*i.price),0);
    const vat = subtotal * 0.07;
    const box = document.getElementById('inv-totals');
    if(box) box.innerHTML = `
        <div style="display:flex; justify-content:space-between; margin-bottom:8px; color:var(--muted)"><span>มูลค่าสินค้ารวม</span><span>${formatMoney(subtotal)}</span></div>
        <div style="display:flex; justify-content:space-between; margin-bottom:12px; color:var(--muted)"><span>ภาษี (VAT 7%)</span><span>${formatMoney(vat)}</span></div>
        <div style="display:flex; justify-content:space-between; font-size:16px; font-weight:700; border-top:1px solid var(--border); padding-top:12px; color:var(--accent)"><span>ยอดรวมทั้งสิ้น</span><span>${formatMoney(subtotal+vat)}</span></div>
    `;
}
function saveNewInvoice() {
    const cusId = document.getElementById('inv-cus').value;
    if(!cusId) return alert('กรุณาเลือกลูกค้า');
    const validItems = currentDraftItems.filter(i=>i.price > 0 && (i.productId || i.name));
    if(validItems.length === 0) return alert('กรุณาเพิ่มรายการสินค้าอย่างน้อย 1 รายการ');

    const subtotal = validItems.reduce((s,i)=>s+(i.qty*i.price),0);
    const newInv = {
        id: "INV-" + new Date().getFullYear() + "-" + String(DB.invoices.length + 1).padStart(3, '0'),
        customerId: cusId, date: document.getElementById('inv-date').value, due: document.getElementById('inv-due').value,
        items: validItems, subtotal: subtotal, vat: subtotal * 0.07, total: subtotal + (subtotal * 0.07), status: "unpaid"
    };
    DB.invoices.push(newInv); saveDB(); showToast(`บันทึก ${newInv.id} สำเร็จ!`); setPage('invoices');
}

// --- 5. LINE OA (UI Reintegrated) ---
function renderLineOA() {
    return `
        <div class="grid-2 fade-up">
            <div>
                <div class="card" style="margin-bottom:16px;">
                    <div style="display:flex; align-items:center; gap:10px; margin-bottom:16px;">
                        <div style="width:40px; height:40px; border-radius:10px; background:#06c75520; display:flex; align-items:center; justify-content:center; font-size:18px;">💬</div>
                        <div><div style="font-size:13px; font-weight:600; color:var(--text);">LINE OA Integration</div><div style="font-size:11px; color:var(--green);">● เชื่อมต่อแล้ว</div></div>
                    </div>
                    ${[["Channel ID","@mybusiness_oa"],["Channel Secret","••••••••••••••••"],["Webhook URL","https://api.mybiz.app/line/webhook"]].map(([k,v])=>`
                        <div style="display:flex; justify-content:space-between; padding:8px 0; border-bottom:1px solid var(--border); font-size:12px;"><span style="color:var(--muted);">${k}</span><span style="color:var(--text); font-family:monospace;">${v}</span></div>
                    `).join('')}
                </div>
                <div class="card">
                    <span class="section-title">Auto Notifications</span>
                    ${[["แจ้งเตือนใบแจ้งหนี้ครบกำหนด",true],["ยืนยันการชำระเงิน",true],["ส่งใบเสนอราคา",true],["Overdue Reminder",false]].map(([l,on])=>`
                        <div style="display:flex; justify-content:space-between; align-items:center; padding:10px 0; border-bottom:1px solid var(--border);">
                            <span style="font-size:12px; color:var(--text);">${l}</span>
                            <div style="width:36px; height:20px; border-radius:10px; background:${on?'var(--accent)':'var(--subtle)'}; position:relative; cursor:pointer;">
                                <div style="width:14px; height:14px; border-radius:7px; background:#fff; position:absolute; top:3px; left:${on?'18px':'3px'}; transition:left .2s;"></div>
                            </div>
                        </div>
                    `).join('')}
                </div>
            </div>
            <div class="card">
                <span class="section-title">AI Chat Automation (Preview)</span>
                <div style="background:var(--surface); border-radius:10px; padding:16px; min-height:200px; margin-bottom:12px;">
                    <div class="chat-bubble">สวัสดีครับ ขอดูใบแจ้งหนี้ล่าสุดได้ไหมครับ</div>
                    <div class="chat-bubble right">สวัสดีครับ คุณมี Invoice รอชำระ 1 ฉบับ รวม ฿26,750 ครับ<br/>ต้องการรับ QR PromptPay เพื่อชำระเงินไหมครับ?</div>
                    <div class="chat-bubble">ขอ QR ได้เลยครับ</div>
                    <div class="chat-bubble right">ส่ง QR PromptPay เรียบร้อยครับ ✅</div>
                </div>
                <div style="display:flex; gap:8px;">
                    <input class="form-control" style="flex:1" placeholder="พิมพ์ข้อความทดสอบ..."/>
                    <button class="btn btn-primary">ส่ง</button>
                </div>
            </div>
        </div>
    `;
}

// --- 6. REPORTS (UI Reintegrated) ---
function renderReports() {
    const reportData = [
        ["มกราคม","฿156,000","฿48,200","฿107,800"], ["กุมภาพันธ์","฿204,500","฿62,000","฿142,500"],
        ["มีนาคม","฿136,800","฿41,500","฿95,300"], ["เมษายน","฿249,600","฿78,400","฿171,200"]
    ];
    return `
        <div>
            <div class="grid-3 fade-up" style="margin-bottom:20px;">
                ${[["รายได้ทั้งหมด (YTD)","฿746,900","var(--green)"],["ค่าใช้จ่าย (YTD)","฿229,100","var(--red)"],["กำไรสุทธิ (YTD)","฿517,800","var(--accent)"]].map(([l,v,c])=>`
                <div class="card"><div class="kpi-label">${l}</div><div class="kpi-value" style="color:${c}">${v}</div></div>
                `).join('')}
            </div>
            <div class="table-wrap fade-up" style="animation-delay:0.1s">
                <div class="table-header"><span class="section-title" style="margin:0">รายงานรายได้รายเดือน</span><button class="btn btn-ghost">Export Excel</button></div>
                <table>
                    <thead><tr><th>เดือน</th><th>รายได้</th><th>ค่าใช้จ่าย</th><th>กำไรสุทธิ</th></tr></thead>
                    <tbody>${reportData.map(([m,r,e,p])=>`<tr><td>${m}</td><td style="color:var(--green); font-weight:500;">${r}</td><td style="color:var(--red); font-weight:500;">${e}</td><td style="color:var(--accent); font-weight:600;">${p}</td></tr>`).join('')}</tbody>
                </table>
            </div>
        </div>
    `;
}

// --- 7. SETTINGS ---
function renderSettings() {
    return `
        <div class="grid-2 fade-up">
            <div>
                <div class="card">
                    <span class="section-title">ข้อมูลบริษัท (แสดงบนเอกสาร PDF)</span>
                    <div class="form-group"><label>ชื่อบริษัท</label><input id="s-name" class="form-control" value="${DB.settings.companyName}"></div>
                    <div class="form-group"><label>เลขผู้เสียภาษี</label><input id="s-tax" class="form-control" value="${DB.settings.taxId}"></div>
                    <div class="form-group"><label>ที่อยู่</label><textarea id="s-addr" class="form-control" rows="3">${DB.settings.address}</textarea></div>
                    <button class="btn btn-primary" onclick="saveSettings()">บันทึกข้อมูลบริษัท</button>
                </div>
                <div class="card">
                    <span class="section-title">ธีมสี</span>
                    <div style="display:flex; gap:10px; flex-wrap:wrap;">
                        ${["#0ea5e9","#6366f1","#10b981","#f59e0b","#f43f5e","#8b5cf6"].map(c=>`<div style="width:32px; height:32px; border-radius:8px; background:${c}; cursor:pointer; border:${c==='#0ea5e9'?`3px solid #fff`:'none'}"></div>`).join('')}
                    </div>
                </div>
            </div>
            <div>
                <div class="card">
                    <span class="section-title">SaaS Plan</span>
                    <div style="background:var(--accentSoft); border:1px solid var(--accentSoft); border-radius:10px; padding:16px; margin-bottom:12px;">
                        <div style="font-size:11px; color:var(--accent); text-transform:uppercase; letter-spacing:1px;">Pro Plan</div>
                        <div style="font-family:'Syne'; font-size:24px; font-weight:700; margin:4px 0;">฿990<span style="font-size:13px; font-weight:400; color:var(--muted);">/เดือน</span></div>
                        <div style="font-size:11px; color:var(--muted);">เอกสาร 1,000 ฉบับ/เดือน · 5 Users · LINE OA</div>
                    </div>
                    <button class="btn btn-primary" style="width:100%; justify-content:center;">จัดการแพ็กเกจ</button>
                </div>
            </div>
        </div>
    `;
}
function saveSettings() {
    DB.settings.companyName = document.getElementById('s-name').value; DB.settings.taxId = document.getElementById('s-tax').value; DB.settings.address = document.getElementById('s-addr').value;
    saveDB(); showToast('บันทึกการตั้งค่าสำเร็จ'); renderSidebar();
}

// --- 8. PLACEHOLDER (For incomplete pages) ---
function renderPlaceholder(pageId) {
    return `
        <div class="empty fade-up">
            <div class="empty-icon">◈</div>
            <div style="font-size:16px; color:var(--text); margin-bottom:6px; font-weight:600;">โมดูล ${PAGE_TITLES[pageId] || pageId}</div>
            <div style="margin-bottom:20px;">ส่วนนี้ถูกจำลองไว้เป็นโครงสร้างเมนู สามารถนำไปต่อยอดพัฒนาเพิ่มได้ในอนาคต</div>
            <button class="btn btn-ghost" onclick="setPage('dashboard')">กลับหน้าแรก</button>
        </div>
    `;
}

/* ==========================================
   3. HELPER LOGIC (Modals & Print)
   ========================================== */
function openCustomerModal() {
    showModal(`
        <div class="modal-header"><span>เพิ่มลูกค้าใหม่</span><button class="modal-close" onclick="closeModal()">×</button></div>
        <div class="form-group"><label>ชื่อบริษัท / ลูกค้า *</label><input id="c-name" class="form-control"></div>
        <div class="grid-2"><div class="form-group"><label>เลขผู้เสียภาษี</label><input id="c-tax" class="form-control"></div><div class="form-group"><label>เบอร์โทร</label><input id="c-phone" class="form-control"></div></div>
        <button class="btn btn-primary" style="width:100%; margin-top:10px;" onclick="saveCustomer()">บันทึกข้อมูล</button>
    `);
}
function saveCustomer() {
    const name = document.getElementById('c-name').value; if(!name) return alert('กรุณากรอกชื่อลูกค้า');
    DB.customers.push({ id: generateId('C'), name, taxId: document.getElementById('c-tax').value, phone: document.getElementById('c-phone').value });
    saveDB(); closeModal(); setPage('customers'); showToast('บันทึกสำเร็จ');
}
function deleteCustomer(id) { if(confirm('ลบลูกค้านี้?')) { DB.customers = DB.customers.filter(c=>c.id!==id); saveDB(); setPage('customers'); } }

function openProductModal() {
    showModal(`
        <div class="modal-header"><span>เพิ่มสินค้า/บริการ</span><button class="modal-close" onclick="closeModal()">×</button></div>
        <div class="form-group"><label>ชื่อรายการ *</label><input id="p-name" class="form-control"></div>
        <div class="form-group"><label>ราคา (บาท) *</label><input id="p-price" type="number" class="form-control" value="0"></div>
        <button class="btn btn-primary" style="width:100%; margin-top:10px;" onclick="saveProduct()">บันทึกข้อมูล</button>
    `);
}
function saveProduct() {
    const name = document.getElementById('p-name').value, price = document.getElementById('p-price').value; if(!name) return alert('กรุณากรอกชื่อ');
    DB.products.push({ id: generateId('P'), name, price: Number(price) }); saveDB(); closeModal(); setPage('products'); showToast('บันทึกสำเร็จ');
}
function deleteProduct(id) { if(confirm('ลบสินค้านี้?')) { DB.products = DB.products.filter(p=>p.id!==id); saveDB(); setPage('products'); } }

function markPaid(id) { const inv = DB.invoices.find(i=>i.id===id); if(inv) { inv.status = 'paid'; saveDB(); setPage('invoices'); showToast('รับชำระเงินแล้ว'); } }
function deleteInvoice(id) { if(confirm('ลบเอกสารนี้?')) { DB.invoices = DB.invoices.filter(i=>i.id!==id); saveDB(); setPage('invoices'); } }

function showModal(html) { document.getElementById('modal-box').innerHTML = html; document.getElementById('modal').classList.add('active'); }
function closeModal() { document.getElementById('modal').classList.remove('active'); }

// PRINT LOGIC
function printInvoice(invId) {
    const inv = DB.invoices.find(i=>i.id === invId);
    const cus = DB.customers.find(c=>c.id === inv.customerId);
    const comp = DB.settings;
    const printArea = document.getElementById('print-area');
    printArea.style.display = 'block';
    
    printArea.innerHTML = `
        <div style="max-width:800px; margin:0 auto; padding:40px; border:1px solid #ddd;">
            <div class="print-header">
                <div><h2 style="margin-bottom:5px;">${comp.companyName}</h2><div style="font-size:14px; color:#555;">เลขผู้เสียภาษี: ${comp.taxId}<br>${comp.address}</div></div>
                <div style="text-align:right;"><h1 style="color:#0ea5e9; font-family:'Syne'">INVOICE</h1><div style="font-size:14px;"><strong>ใบแจ้งหนี้</strong></div></div>
            </div>
            <div style="display:flex; justify-content:space-between; margin-bottom:30px;">
                <div style="width:50%; background:#f9f9f9; padding:15px; border-radius:5px;"><div style="font-size:12px; font-weight:bold; color:#777;">ลูกค้า (CUSTOMER)</div><div style="font-size:16px; font-weight:bold; margin-top:5px;">${cus.name}</div><div style="font-size:14px; margin-top:5px;">โทร: ${cus.phone || '-'}<br>เลขผู้เสียภาษี: ${cus.taxId || '-'}</div></div>
                <div style="width:40%;"><table style="width:100%; font-size:14px;"><tr><td style="padding:5px 0; border:none;"><strong>เลขที่เอกสาร:</strong></td><td style="text-align:right; border:none; color:#0ea5e9; font-weight:bold;">${inv.id}</td></tr><tr><td style="padding:5px 0; border:none;"><strong>วันที่ออก:</strong></td><td style="text-align:right; border:none;">${inv.date}</td></tr></table></div>
            </div>
            <table class="print-table" style="width:100%; border-collapse:collapse; text-align:left;">
                <thead><tr><th style="padding:10px; width:50px; text-align:center;">ลำดับ</th><th style="padding:10px;">รายการ</th><th style="padding:10px; width:80px; text-align:center;">จำนวน</th><th style="padding:10px; width:120px; text-align:right;">ราคา/หน่วย</th><th style="padding:10px; width:150px; text-align:right;">จำนวนเงิน</th></tr></thead>
                <tbody>${inv.items.map((it, i) => `<tr><td style="text-align:center">${i+1}</td><td>${it.name}</td><td style="text-align:center">${it.qty}</td><td style="text-align:right">${formatMoney(it.price)}</td><td style="text-align:right">${formatMoney(it.qty * it.price)}</td></tr>`).join('')}</tbody>
            </table>
            <div class="print-totals">
                <div class="row"><span>มูลค่าสินค้ารวม:</span><span>${formatMoney(inv.subtotal)}</span></div>
                <div class="row"><span>ภาษีมูลค่าเพิ่ม (7%):</span><span>${formatMoney(inv.vat)}</span></div>
                <div class="row" style="border-top:2px solid #000; padding-top:10px; font-weight:bold; font-size:18px;"><span>ยอดรวมทั้งสิ้น:</span><span style="color:#0ea5e9">${formatMoney(inv.total)}</span></div>
            </div>
            <div style="clear:both;"></div>
        </div>
    `;
    setTimeout(() => { window.print(); printArea.style.display = 'none'; }, 500);
}

// Start
setPage('dashboard');
</script>
</body>
</html>

```
