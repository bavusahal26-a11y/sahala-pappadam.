# sahala-pappadam.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>SAHLA PAPPADAM❤️</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>

<style>
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body { margin: 0; font-family: 'Segoe UI', Roboto, sans-serif; background: linear-gradient(135deg, #f5f7fa 0%, #e4e9f2 100%); color: #333; min-height: 100vh; }

    /* Top Branding Header - Fixed on all pages */
    .brand-banner { background: #000; color: #fff; text-align: center; padding: 5px; font-size: 12px; font-weight: bold; width: 100%; position: sticky; top: 0; z-index: 3000; letter-spacing: 1px; }

    /* Login Screen */
    .login-screen { display: flex; justify-content: center; align-items: center; min-height: 90vh; padding: 20px; }
    .login-card { background: white; padding: 30px; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.08); text-align: center; width: 100%; max-width: 380px; }
    .login-card h2 { color: #006699; margin-bottom: 25px; font-weight: 800; }
    .login-card input { width: 100%; padding: 15px; margin-bottom: 20px; border: 2px solid #edf2f7; border-radius: 12px; text-align: center; font-size: 20px; outline: none; transition: 0.3s; }

    /* Dashboard */
    .home { display: none; padding: 20px; max-width: 1000px; margin: auto; }
    .home-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 30px; padding-top: 10px; }
    .brand-title h1 { margin: 0; color: #006699; font-size: 28px; font-weight: 900; text-transform: uppercase; }
    .brand-title p { margin: 5px 0; color: #718096; font-size: 14px; }
    .logout-btn { background: #fff; border: 1px solid #cbd5e0; padding: 8px 18px; border-radius: 8px; font-weight: bold; cursor: pointer; }

    .dashboard-grid { display: grid; gap: 20px; margin-bottom: 40px; }
    .dash-card { background: #fff; border-radius: 15px; padding: 25px; border: 1px solid #e2e8f0; box-shadow: 0 4px 6px rgba(0,0,0,0.02); }
    .dash-card h3 { margin: 0 0 10px 0; display: flex; align-items: center; gap: 10px; font-size: 1.3rem; }
    .dash-card p { color: #718096; margin-bottom: 20px; font-size: 0.95rem; }

    .btn-create { background: #006699; color: white; width: 100%; padding: 14px; border-radius: 8px; border: none; font-weight: bold; font-size: 16px; cursor: pointer; }
    .btn-history { background: #f68b1e; color: white; width: 100%; padding: 14px; border-radius: 8px; border: none; font-weight: bold; font-size: 16px; cursor: pointer; }

    /* Receipt */
    .receipt-container { width: 100%; max-width: 700px; margin: auto; padding: 15px; display: none; }
    .receipt { background: #fff; border: 1.5px solid #000; padding: 20px; position: relative; }
    .bill-table { width: 100%; border-collapse: collapse; margin-top: 10px; }
    .bill-table th { background: #000; color: #fff; border: 1px solid #000; padding: 8px; font-size: 11px; }
    .bill-table td { border: 1px solid #000; padding: 8px; font-size: 13px; font-weight: 700; text-align: center; }
    .edit-span { border-bottom: 1px dotted #555; min-width: 50px; display: inline-block; outline: none; }
    .total-label { background: #000; color: #fff; text-align: right !important; padding-right: 15px !important; }

    /* Modal History */
    #historyModal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.6); z-index: 4000; padding: 15px; }
    .modal-content { background: white; width: 100%; max-width: 500px; margin: 20px auto; padding: 20px; border-radius: 15px; max-height: 85vh; overflow-y: auto; }
    .history-item { padding: 15px; border-bottom: 1px solid #eee; display: flex; justify-content: space-between; align-items: center; }
    .history-actions button { margin-left: 5px; padding: 8px; border-radius: 5px; border: none; cursor: pointer; color: white; }
    
    .footer-info { text-align: center; margin-top: 40px; color: #4a5568; font-size: 12px; line-height: 1.6; padding-bottom: 20px; }
</style>
</head>
<body>

<div class="brand-banner">@AIRDOT_DESIGN 8714559096</div>

<div id="adminPanel" class="login-screen">
    <div class="login-card">
        <h2>SAHLA PAPPADAM</h2>
        <input type="password" id="adminPass" inputmode="numeric" placeholder="Enter PIN">
        <button class="btn-create" onclick="checkPass()">LOGIN</button>
    </div>
</div>

<div id="home" class="home">
    <div class="home-header">
        <div class="brand-title">
            <h1>SAHLA PAPPADAM</h1>
            <p>Quotation Management System</p>
        </div>
        <button class="logout-btn" onclick="location.reload()">Logout</button>
    </div>

    <div class="dashboard-grid">
        <div class="dash-card">
            <h3>📝 New Quotation</h3>
            <p>Create a new quotation for your customer</p>
            <button class="btn-create" onclick="openReceipt()">Create New Quotation</button>
        </div>
        <div class="dash-card">
            <h3>📋 History</h3>
            <p>View, edit, and manage saved quotations</p>
            <button class="btn-history" onclick="showHistory()">View History</button>
        </div>
    </div>

    <div class="footer-info">
        <b>SAHLA PAPPADAM</b><br>
        WEST CHLIPARAMBU, PULLIPARAMBU P.O<br>
        MALAPPURAM Dt - 673 634<br>
        📞 9744 881 888 | 9544 881 888 | 0483 2891 888
    </div>
</div>

<div id="historyModal">
    <div class="modal-content">
        <h3 style="margin-top:0">Saved History</h3>
        <div id="historyBody"></div>
        <button class="btn-create" style="background:#718096; margin-top:15px;" onclick="closeHistory()">CLOSE</button>
    </div>
</div>

<div id="receiptPage" class="receipt-container">
    <button onclick="goHome()" style="margin-bottom:10px; cursor:pointer; padding: 8px 15px; border-radius: 5px; border: 1px solid #ccc; background: #fff;">← Back to Dashboard</button>
    
    <div id="receipt" class="receipt">
        <div style="display:flex; justify-content: space-between;">
            <div>
                <h2 style="margin:0; font-size:22px;">SAHLA PAPPADAM</h2>
                <p style="font-size:11px; margin:2px 0;">WEST CHLIPARAMBU, PULLIPARAMBU P.O<br>MALAPPURAM Dt - 673 634</p>
            </div>
            <div style="text-align:right; font-size:11px; font-weight:bold;">
                9744 881 888<br>9544 881 888<br>0483 2891 888
            </div>
        </div>

        <div style="text-align:center; border-top:2px solid #000; border-bottom:2px solid #000; margin:15px 0; padding:5px 0;">
            <b style="text-decoration: underline; letter-spacing: 2px;">QUOTATION</b>
        </div>

        <div style="display:flex; justify-content:space-between; font-size:13px; font-weight:bold; margin-bottom:10px;">
            <span>No: <span contenteditable="true" id="qNo" class="edit-span"></span></span>
            <span>Date: <span contenteditable="true" id="qDate" class="edit-span"></span></span>
        </div>
        <div style="font-weight:bold; margin-bottom:10px; border-bottom:1px solid #000; padding-bottom: 2px;">
            To: <span contenteditable="true" id="qTo" class="edit-span" style="width:80%"></span>
        </div>

        <table class="bill-table">
            <thead>
                <tr>
                    <th style="width:20%">RATE</th>
                    <th style="width:40%">PARTICULARS</th>
                    <th style="width:15%">QTY</th>
                    <th style="width:25%">AMOUNT</th>
                </tr>
            </thead>
            <tbody id="billBody"></tbody>
            <tfoot>
                <tr style="font-weight:900;">
                    <td colspan="3" class="total-label">TOTAL</td>
                    <td id="totalAmt">0.00</td>
                </tr>
            </tfoot>
        </table>

        <div style="margin-top:30px; display:flex; justify-content:flex-end;">
            <div style="width:150px; text-align:center;">
                <div style="border-top:1.5px solid #000; margin-bottom:5px;"></div>
                <div style="font-size:10px; font-weight:bold;">SIGNATURE</div>
                <span contenteditable="true" id="sigName" style="font-size:12px; font-weight:900; display: block; border-bottom: 1px dotted #ccc; min-height: 15px;"></span>
            </div>
        </div>
    </div>

    <button class="btn-create" style="background:#28a745; margin-top:20px;" onclick="saveData()">💾 SAVE / UPDATE</button>
    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 10px;">
        <button class="btn-create" style="background: #007bff;" onclick="downloadCurrent()">📥 DOWNLOAD</button>
        <button class="btn-create" style="background: #25D366;" onclick="shareCurrent()">📤 SHARE</button>
    </div>
</div>

<script>
    const STORAGE_KEY = "sahla_data_v5";
    let currentEditingId = null;

    function checkPass() {
        if(document.getElementById("adminPass").value === "3113") {
            document.getElementById("adminPanel").style.display = "none";
            document.getElementById("home").style.display = "block";
        } else { alert("Wrong PIN!"); }
    }

    function generateRows() {
        const body = document.getElementById('billBody');
        body.innerHTML = "";
        for(let i=0; i<10; i++) {
            body.innerHTML += `<tr>
                <td contenteditable="true" class="rate-cell" oninput="calc()"></td>
                <td contenteditable="true" style="text-align:left"></td>
                <td contenteditable="true" class="qty-cell" oninput="calc()"></td>
                <td class="amt-cell"></td>
            </tr>`;
        }
    }

    function openReceipt() {
        currentEditingId = null;
        generateRows();
        document.getElementById("qNo").innerText = "";
        document.getElementById("qTo").innerText = "";
        document.getElementById("sigName").innerText = "";
        document.getElementById("qDate").innerText = new Date().toLocaleDateString('en-GB');
        document.getElementById("home").style.display = "none";
        document.getElementById("receiptPage").style.display = "block";
        calc();
    }

    function calc() {
        let total = 0;
        document.querySelectorAll('#billBody tr').forEach(row => {
            const rate = parseFloat(row.cells[0].innerText) || 0;
            const qty = parseFloat(row.cells[2].innerText) || 0;
            const amt = rate * qty;
            row.cells[3].innerText = amt > 0 ? amt.toFixed(2) : "";
            total += amt;
        });
        document.getElementById('totalAmt').innerText = total.toFixed(2);
    }

    function goHome() {
        document.getElementById("receiptPage").style.display = "none";
        document.getElementById("home").style.display = "block";
    }

    async function saveData() {
        const name = document.getElementById("qTo").innerText;
        if(!name) return alert("Please enter Customer Name");
        
        const canvas = await html2canvas(document.getElementById("receipt"), { scale: 2 });
        const imgData = canvas.toDataURL("image/png");

        const items = [];
        document.querySelectorAll('#billBody tr').forEach(row => {
            items.push({
                r: row.cells[0].innerText,
                p: row.cells[1].innerText,
                q: row.cells[2].innerText
            });
        });

        const bill = {
            id: currentEditingId || Date.now(),
            no: document.getElementById("qNo").innerText,
            date: document.getElementById("qDate").innerText,
            name: name,
            sig: document.getElementById("sigName").innerText,
            items: items,
            img: imgData
        };

        let history = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
        
        if(currentEditingId) {
            const index = history.findIndex(b => b.id === currentEditingId);
            history[index] = bill;
            alert("Updated Successfully!");
        } else {
            history.push(bill);
            alert("Saved Successfully!");
        }

        localStorage.setItem(STORAGE_KEY, JSON.stringify(history));
        goHome();
    }

    function showHistory() {
        const history = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
        const body = document.getElementById("historyBody");
        body.innerHTML = history.length ? "" : "<p>No records found</p>";
        history.reverse().forEach(item => {
            body.innerHTML += `
            <div class="history-item">
                <div><b>${item.name}</b><br><small>${item.date}</small></div>
                <div class="history-actions">
                    <button style="background:#007bff" onclick="editBill(${item.id})">✎</button>
                    <button style="background:#dc3545" onclick="deleteBill(${item.id})">❌</button>
                    <button style="background:#28a745" onclick="downloadImg('${item.img}')">📥</button>
                </div>
            </div>`;
        });
        document.getElementById("historyModal").style.display = "block";
    }

    function editBill(id) {
        const history = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
        const bill = history.find(b => b.id === id);
        if(!bill) return;

        currentEditingId = id;
        document.getElementById("qNo").innerText = bill.no || "";
        document.getElementById("qDate").innerText = bill.date;
        document.getElementById("qTo").innerText = bill.name;
        document.getElementById("sigName").innerText = bill.sig || "";

        const body = document.getElementById('billBody');
        body.innerHTML = "";
        bill.items.forEach(data => {
            body.innerHTML += `<tr>
                <td contenteditable="true" class="rate-cell" oninput="calc()">${data.r}</td>
                <td contenteditable="true" style="text-align:left">${data.p}</td>
                <td contenteditable="true" class="qty-cell" oninput="calc()">${data.q}</td>
                <td class="amt-cell"></td>
            </tr>`;
        });
        
        // Fill empty rows if less than 10
        for(let i = bill.items.length; i < 10; i++) {
            body.innerHTML += `<tr><td contenteditable="true" class="rate-cell" oninput="calc()"></td><td contenteditable="true"></td><td contenteditable="true" class="qty-cell" oninput="calc()"></td><td class="amt-cell"></td></tr>`;
        }

        calc();
        closeHistory();
        document.getElementById("home").style.display = "none";
        document.getElementById("receiptPage").style.display = "block";
    }

    function deleteBill(id) {
        if(confirm("Are you sure you want to delete this bill?")) {
            let history = JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]");
            history = history.filter(b => b.id !== id);
            localStorage.setItem(STORAGE_KEY, JSON.stringify(history));
            showHistory();
        }
    }

    function downloadImg(data) {
        const a = document.createElement("a");
        a.href = data; a.download = `Quotation_${Date.now()}.png`; a.click();
    }

    function closeHistory() { document.getElementById("historyModal").style.display = "none"; }

    function downloadCurrent() {
        html2canvas(document.getElementById("receipt"), { scale: 2 }).then(canvas => {
            downloadImg(canvas.toDataURL("image/png"));
        });
    }

    async function shareCurrent() {
        const canvas = await html2canvas(document.getElementById("receipt"), { scale: 2 });
        canvas.toBlob(async blob => {
            const file = new File([blob], "Quotation.png", { type: "image/png" });
            if (navigator.canShare && navigator.canShare({ files: [file] })) {
                await navigator.share({ files: [file], title: 'Sahla Pappadam Quotation' });
            } else {
                alert("Sharing not supported on this browser. Please Download and share.");
            }
        });
    }
</script>

</body>
</html>
