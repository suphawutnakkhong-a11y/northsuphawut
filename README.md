<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>North Sphawut - ระบบจัดการสินค้าคงคลัง</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            backdrop-filter: blur(10px);
        }

        .header {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 2.5em;
            font-weight: 700;
            margin-bottom: 10px;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
        }

        .header p {
            font-size: 1.1em;
            opacity: 0.9;
        }

        .tabs {
            display: flex;
            background: #f8f9fa;
            border-bottom: 2px solid #e9ecef;
            overflow-x: auto;
        }

        .tab {
            flex: 1;
            padding: 15px 20px;
            background: #f8f9fa;
            border: none;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            color: #495057;
            transition: all 0.3s ease;
            position: relative;
            min-width: 120px;
        }

        .tab:hover {
            background: #e9ecef;
            color: #007bff;
        }

        .tab.active {
            background: white;
            color: #007bff;
        }

        .tab.active::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            right: 0;
            height: 3px;
            background: linear-gradient(90deg, #007bff, #0056b3);
        }

        .tab-content {
            display: none;
            padding: 30px;
            min-height: 500px;
        }

        .tab-content.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .form-row.full {
            grid-template-columns: 1fr;
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #495057;
        }

        input, select, textarea {
            width: 100%;
            padding: 12px 15px;
            border: 2px solid #e9ecef;
            border-radius: 10px;
            font-size: 14px;
            transition: all 0.3s ease;
            background: white;
        }

        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.1);
        }

        .btn {
            background: linear-gradient(135deg, #007bff 0%, #0056b3 100%);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 600;
            transition: all 0.3s ease;
            margin-right: 10px;
            margin-bottom: 10px;
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 123, 255, 0.3);
        }

        .btn-success {
            background: linear-gradient(135deg, #28a745 0%, #1e7e34 100%);
        }

        .btn-danger {
            background: linear-gradient(135deg, #dc3545 0%, #c82333 100%);
        }

        .btn-warning {
            background: linear-gradient(135deg, #ffc107 0%, #e0a800 100%);
            color: #212529;
        }

        .qr-btn {
            background: linear-gradient(135deg, #6f42c1 0%, #5a32a3 100%);
            padding: 8px 15px;
            font-size: 12px;
        }

        .table-container {
            overflow-x: auto;
            margin-top: 20px;
            border-radius: 15px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
            border-radius: 15px;
            overflow: hidden;
        }

        th, td {
            padding: 15px;
            text-align: left;
            border-bottom: 1px solid #e9ecef;
        }

        th {
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
            font-weight: 700;
            color: #495057;
        }

        tr:hover {
            background: #f8f9fa;
        }

        .status-low {
            color: #dc3545;
            font-weight: 600;
        }

        .status-normal {
            color: #28a745;
            font-weight: 600;
        }

        .alert {
            padding: 15px 20px;
            margin-bottom: 20px;
            border-radius: 10px;
            font-weight: 500;
        }

        .alert-success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .alert-danger {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 20px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
        }

        .card h3 {
            margin-bottom: 20px;
            color: #495057;
            font-size: 1.4em;
        }

        .invoice-item {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 2fr auto;
            gap: 15px;
            align-items: end;
            margin-bottom: 15px;
            padding: 15px;
            background: #f8f9fa;
            border-radius: 10px;
        }

        .total-section {
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
            padding: 20px;
            border-radius: 10px;
            margin-top: 20px;
        }

        .total-amount {
            font-size: 1.5em;
            font-weight: 700;
            color: #007bff;
            text-align: right;
        }

        .filters {
            display: flex;
            gap: 15px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .stat-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: white;
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
            border-left: 4px solid #007bff;
        }

        .stat-number {
            font-size: 2em;
            font-weight: 700;
            color: #007bff;
            margin-bottom: 5px;
        }

        .stat-label {
            color: #6c757d;
            font-size: 0.9em;
        }

        .search-container {
            position: relative;
            margin-bottom: 15px;
        }

        .search-results {
            position: absolute;
            top: 100%;
            left: 0;
            right: 0;
            background: white;
            border: 1px solid #e9ecef;
            border-top: none;
            border-radius: 0 0 10px 10px;
            max-height: 200px;
            overflow-y: auto;
            z-index: 1000;
            display: none;
        }

        .search-result {
            padding: 10px 15px;
            cursor: pointer;
            border-bottom: 1px solid #f8f9fa;
        }

        .search-result:hover {
            background: #f8f9fa;
        }

        .invoice-header {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
        }

        .search-section {
            background: white;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            border: 2px solid #e9ecef;
        }

        .search-section h4 {
            margin-bottom: 15px;
            color: #495057;
        }

        .search-buttons {
            display: flex;
            gap: 10px;
            margin-top: 10px;
            flex-wrap: wrap;
        }

        .invoice-items-section {
            background: white;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            border: 2px solid #e9ecef;
        }

        .invoice-items-section h4 {
            margin-bottom: 15px;
            color: #495057;
        }

        .items-summary {
            background: #f8f9fa;
            padding: 15px;
            border-radius: 8px;
            margin-top: 15px;
        }

        .summary-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .pricing-section {
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
        }

        .pricing-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }

        .pricing-item {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .pricing-item label {
            font-weight: 600;
            color: #495057;
            margin-bottom: 0;
        }

        .pricing-item input {
            padding: 10px;
            border: 2px solid #dee2e6;
            border-radius: 8px;
        }

        .pricing-item .amount {
            background: white;
            padding: 12px 15px;
            border-radius: 8px;
            font-size: 1.1em;
            font-weight: 600;
            color: #007bff;
            text-align: right;
        }

        .total-item {
            grid-column: span 2;
            text-align: center;
        }

        .total-item .total-amount {
            background: linear-gradient(135deg, #007bff 0%, #0056b3 100%);
            color: white;
            padding: 20px;
            border-radius: 15px;
            font-size: 1.8em;
            font-weight: 700;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
        }

        .payment-section, .delivery-section {
            background: white;
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            border: 2px solid #e9ecef;
        }

        .payment-section h4, .delivery-section h4 {
            margin-bottom: 15px;
            color: #495057;
        }

        .change-amount {
            background: #d4edda;
            color: #155724;
            padding: 12px 15px;
            border-radius: 8px;
            font-size: 1.2em;
            font-weight: 600;
            text-align: right;
            border: 2px solid #c3e6cb;
        }

        .action-buttons {
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
            padding: 20px 0;
        }

        .invoice-preview {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.8);
            z-index: 2000;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .preview-content {
            background: white;
            border-radius: 15px;
            max-width: 800px;
            width: 100%;
            max-height: 90vh;
            overflow-y: auto;
        }

        .preview-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px;
            border-bottom: 2px solid #e9ecef;
        }

        .preview-body {
            padding: 30px;
        }

        .invoice-template {
            font-family: 'Arial', sans-serif;
        }

        .invoice-template h1 {
            text-align: center;
            color: #007bff;
            margin-bottom: 30px;
        }

        .invoice-info {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-bottom: 30px;
        }

        .invoice-table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }

        .invoice-table th,
        .invoice-table td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }

        .invoice-table th {
            background: #f8f9fa;
            font-weight: bold;
        }

        .invoice-summary {
            text-align: right;
            margin-top: 20px;
        }

        .invoice-summary div {
            margin: 8px 0;
            font-size: 1.1em;
        }

        .invoice-summary .final-total {
            font-size: 1.5em;
            font-weight: bold;
            color: #007bff;
            border-top: 2px solid #007bff;
            padding-top: 10px;
            margin-top: 15px;
        }

        .enhanced-invoice-item {
            display: grid;
            grid-template-columns: 3fr 1fr 1fr 1fr 1fr auto;
            gap: 15px;
            align-items: end;
            margin-bottom: 15px;
            padding: 20px;
            background: #f8f9fa;
            border-radius: 10px;
            border-left: 4px solid #007bff;
        }

        .item-details {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }

        .item-name {
            font-weight: 600;
            color: #495057;
        }

        .item-code {
            font-size: 0.9em;
            color: #6c757d;
        }

        .item-stock {
            font-size: 0.8em;
            color: #28a745;
            font-weight: 500;
        }

        .quantity-controls {
            display: flex;
            align-items: center;
            gap: 5px;
        }

        .qty-btn {
            background: #007bff;
            color: white;
            border: none;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .qty-btn:hover {
            background: #0056b3;
        }

        .qty-input {
            width: 60px;
            text-align: center;
            padding: 8px;
            border: 2px solid #dee2e6;
            border-radius: 5px;
        }

        .item-total {
            font-weight: 600;
            color: #007bff;
            font-size: 1.1em;
        }

        .stock-warning {
            color: #dc3545;
            font-weight: 600;
            font-size: 0.8em;
        }

        .customer-info {
            background: #e3f2fd;
            padding: 15px;
            border-radius: 8px;
            margin-bottom: 20px;
        }

        @media (max-width: 768px) {
            .pricing-grid {
                grid-template-columns: 1fr;
            }
            
            .total-item {
                grid-column: span 1;
            }
            
            .enhanced-invoice-item {
                grid-template-columns: 1fr;
                gap: 10px;
            }
            
            .action-buttons {
                flex-direction: column;
                align-items: stretch;
            }
            
            .action-buttons .btn {
                margin: 5px 0;
            }
        }

        @media (max-width: 768px) {
            .container {
                margin: 0;
                border-radius: 0;
            }
            
            .form-row {
                grid-template-columns: 1fr;
            }
            
            .invoice-item {
                grid-template-columns: 1fr;
            }
            
            .tabs {
                flex-wrap: nowrap;
            }
            
            .tab {
                font-size: 12px;
                padding: 12px 15px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>North Sphawut</h1>
            <p>ระบบจัดการสินค้าน้องนอร์ทสุดหล่อ</p>
        </div>

        <div class="tabs">
            <button class="tab active" onclick="showTab('products')">ข้อมูลสินค้า</button>
            <button class="tab" onclick="showTab('sales')">ขาย</button>
            <button class="tab" onclick="showTab('purchases')">ซื้อ</button>
            <button class="tab" onclick="showTab('stock-report')">รายงานสินค้าคงเหลือ</button>
            <button class="tab" onclick="showTab('sales-report')">รายงานขาย</button>
            <button class="tab" onclick="showTab('purchase-report')">รายงานซื้อ</button>
        </div>

        <!-- ข้อมูลสินค้า -->
        <div id="products" class="tab-content active">
            <div class="card">
                <h3>📦 จัดการข้อมูลสินค้า</h3>
                <div id="product-alert"></div>
                <form id="product-form">
                    <div class="form-row">
                        <div class="form-group">
                            <label for="product-code">รหัสสินค้า</label>
                            <div style="display: flex; gap: 10px;">
                                <input type="text" id="product-code" required>
                                <button type="button" class="btn qr-btn" onclick="simulateQRScan('product')">📱 QR Scan</button>
                            </div>
                        </div>
                        <div class="form-group">
                            <label for="product-name">ชื่อสินค้า</label>
                            <input type="text" id="product-name" required>
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label for="product-stock">สต็อก</label>
                            <input type="number" id="product-stock" value="0" min="0">
                        </div>
                        <div class="form-group">
                            <label for="product-unit">หน่วยนับ</label>
                            <select id="product-unit">
                                <option value="ชิ้น">ชิ้น</option>
                                <option value="กล่อง">กล่อง</option>
                                <option value="แพ็ค">เเพ็ค</option>
                                <option value="ลัง">ลัง</option>
                                <option value="กิโลกรัม">กิโลกรัม</option>
                            </select>
                        </div>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label for="product-sell-price">ราคาขาย</label>
                            <input type="number" id="product-sell-price" step="0.01" min="0">
                        </div>
                        <div class="form-group">
                            <label for="product-buy-price">ราคาซื้อ</label>
                            <input type="number" id="product-buy-price" step="0.01" min="0">
                        </div>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label for="product-min-stock">จำนวนขั้นต่ำที่ต้องการเตือน</label>
                            <input type="number" id="product-min-stock" value="10" min="0">
                        </div>
                        <div class="form-group">
                            <label for="product-location">ที่เก็บ</label>
                            <select id="product-location">
                                <option value="คลังหลัก">คลังหลัก</option>
                                <option value="คลังสำรอง">คลังสำรอง</option>
                                <option value="หน้าร้าน">หน้าร้าน</option>
                                <option value="โกดัง A">โกดัง A</option>
                                <option value="โกดัง B">โกดัง B</option>
                            </select>
                        </div>
                    </div>

                    <div class="form-group">
                        <label for="product-notes">หมายเหตุ / รายการตรวจซ่อม</label>
                        <textarea id="product-notes" rows="3" placeholder="บันทึกประวัติการซ่อม หรือหมายเหตุอื่นๆ"></textarea>
                    </div>

                    <button type="submit" class="btn btn-success">💾 บันทึกสินค้า</button>
                    <button type="button" class="btn" onclick="clearProductForm()">🗑️ ล้างข้อมูล</button>
                </form>
            </div>

            <div class="table-container">
                <table id="products-table">
                    <thead>
                        <tr>
                            <th>รหัสสินค้า</th>
                            <th>ชื่อสินค้า</th>
                            <th>สต็อก</th>
                            <th>หน่วย</th>
                            <th>ราคาขาย</th>
                            <th>ราคาซื้อ</th>
                            <th>ที่เก็บ</th>
                            <th>จัดการ</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>
        </div>

        <!-- ขาย -->
        <div id="sales" class="tab-content">
            <div class="card">
                <h3>💰 สร้างบิลขาย</h3>
                <div id="sales-alert"></div>
                
                <!-- ข้อมูลหัวบิล -->
                <div class="invoice-header">
                    <div class="form-row">
                        <div class="form-group">
                            <label>เลขที่เอกสาร</label>
                            <div class="doc-number" id="sales-doc-number"></div>
                        </div>
                        <div class="form-group">
                            <label>วันที่</label>
                            <input type="date" id="sales-date" value="">
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label>ชื่อลูกค้า</label>
                            <input type="text" id="customer-name" placeholder="ชื่อลูกค้า (ไม่บังคับ)">
                        </div>
                        <div class="form-group">
                            <label>เบอร์โทร</label>
                            <input type="tel" id="customer-phone" placeholder="เบอร์โทรลูกค้า (ไม่บังคับ)">
                        </div>
                    </div>

                    <div class="form-group">
                        <label>ที่อยู่ลูกค้า</label>
                        <textarea id="customer-address" rows="2" placeholder="ที่อยู่ลูกค้า (ไม่บังคับ)"></textarea>
                    </div>
                </div>

                <!-- ค้นหาและเพิ่มสินค้า -->
                <div class="search-section">
                    <h4>🔍 เพิ่มสินค้าในบิล</h4>
                    <div class="search-container">
                        <input type="text" id="sales-search" placeholder="ค้นหาสินค้า (พิมพ์ชื่อหรือรหัสสินค้า)">
                        <div class="search-results" id="sales-search-results"></div>
                    </div>
                    <div class="search-buttons">
                        <button type="button" class="btn qr-btn" onclick="simulateQRScan('sales')">📱 QR Scan</button>
                        <button type="button" class="btn" onclick="showAllProducts()">📋 แสดงสินค้าทั้งหมด</button>
                        <button type="button" class="btn btn-warning" onclick="showFavoriteProducts()">⭐ สินค้าขายดี</button>
                    </div>
                </div>

                <!-- รายการสินค้าในบิล -->
                <div class="invoice-items-section">
                    <h4>📝 รายการสินค้า</h4>
                    <div id="sales-items"></div>
                    <div class="items-summary" id="items-summary" style="display: none;">
                        <div class="summary-row">
                            <span>จำนวนรายการ: <strong id="total-items">0</strong> รายการ</span>
                            <span>จำนวนชิ้นรวม: <strong id="total-quantity">0</strong> ชิ้น</span>
                        </div>
                    </div>
                </div>

                <!-- การคำนวณราคา -->
                <div class="pricing-section">
                    <div class="pricing-grid">
                        <div class="pricing-item">
                            <label>ยอดรวมสินค้า</label>
                            <div class="amount" id="subtotal">0.00</div>
                        </div>
                        
                        <div class="pricing-item">
                            <label>ส่วนลด (%)</label>
                            <input type="number" id="discount-percent" min="0" max="100" step="0.01" value="0" onchange="calculateTotal()">
                        </div>
                        
                        <div class="pricing-item">
                            <label>ส่วนลด (บาท)</label>
                            <input type="number" id="discount-amount" min="0" step="0.01" value="0" onchange="calculateTotal()">
                        </div>
                        
                        <div class="pricing-item">
                            <label>ภาษี (%)</label>
                            <input type="number" id="tax-percent" min="0" max="100" step="0.01" value="7" onchange="calculateTotal()">
                        </div>
                        
                        <div class="pricing-item">
                            <label>ค่าจัดส่ง (บาท)</label>
                            <input type="number" id="shipping-cost" min="0" step="0.01" value="0" onchange="calculateTotal()">
                        </div>
                        
                        <div class="pricing-item total-item">
                            <label>ยอดรวมสุทธิ</label>
                            <div class="total-amount" id="sales-total">0.00</div>
                        </div>
                    </div>
                </div>

                <!-- การชำระเงิน -->
                <div class="payment-section">
                    <h4>💳 การชำระเงิน</h4>
                    <div class="form-row">
                        <div class="form-group">
                            <label>วิธีการชำระ</label>
                            <select id="payment-method">
                                <option value="cash">เงินสด</option>
                                <option value="transfer">โอนเงิน</option>
                                <option value="card">บัตรเครดิต/เดบิต</option>
                                <option value="qr">QR Payment</option>
                                <option value="installment">ผ่อนชำระ</option>
                                <option value="credit">เงินเชื่อ</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>สถานะการชำระ</label>
                            <select id="payment-status">
                                <option value="paid">ชำระแล้ว</option>
                                <option value="partial">ชำระบางส่วน</option>
                                <option value="pending">รอชำระ</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label>จำนวนเงินที่รับ</label>
                            <input type="number" id="received-amount" step="0.01" min="0" onchange="calculateChange()">
                        </div>
                        <div class="form-group">
                            <label>เงินทอน</label>
                            <div class="change-amount" id="change-amount">0.00</div>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label>หมายเหตุการชำระ</label>
                        <textarea id="payment-notes" rows="2" placeholder="หมายเหตุเพิ่มเติม เช่น หมายเลขการโอน, เลขที่บัตร"></textarea>
                    </div>
                </div>

                <!-- การจัดส่ง -->
                <div class="delivery-section">
                    <h4>🚚 การจัดส่ง</h4>
                    <div class="form-row">
                        <div class="form-group">
                            <label>วิธีการจัดส่ง</label>
                            <select id="delivery-method">
                                <option value="pickup">รับที่ร้าน</option>
                                <option value="delivery">จัดส่ง</option>
                                <option value="post">ไปรษณีย์</option>
                                <option value="courier">บริการขนส่ง</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>วันที่จัดส่ง</label>
                            <input type="date" id="delivery-date">
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label>หมายเหตุการจัดส่ง</label>
                        <textarea id="delivery-notes" rows="2" placeholder="หมายเหตุการจัดส่ง เช่น เวลาที่สะดวก, วิธีการติดต่อ"></textarea>
                    </div>
                </div>

                <!-- ปุ่มดำเนินการ -->
                <div class="action-buttons">
                    <button type="button" class="btn btn-success" onclick="saveDraft()">💾 บันทึกร่าง</button>
                    <button type="button" class="btn" onclick="previewInvoice()">👁️ ตัวอย่างบิล</button>
                    <button type="button" class="btn btn-warning" onclick="printInvoice()">🖨️ พิมพ์บิล</button>
                    <button type="button" class="btn btn-success" onclick="confirmSale()">✅ ยืนยันการขาย</button>
                    <button type="button" class="btn btn-danger" onclick="clearSale()">🗑️ ล้างบิล</button>
                </div>
            </div>

            <!-- แสดงบิลตัวอย่าง -->
            <div id="invoice-preview" class="invoice-preview" style="display: none;">
                <div class="preview-content">
                    <div class="preview-header">
                        <h3>ตัวอย่างบิลขาย</h3>
                        <button class="btn" onclick="closePreview()">✖️ ปิด</button>
                    </div>
                    <div id="preview-body"></div>
                </div>
            </div>
        </div>

        <!-- ซื้อ -->
        <div id="purchases" class="tab-content">
            <div class="card">
                <h3>🛒 สร้างรายการซื้อ</h3>
                <div id="purchase-alert"></div>
                
                <div class="form-group">
                    <label>เลขที่เอกสาร</label>
                    <div class="doc-number" id="purchase-doc-number"></div>
                </div>

                <div class="search-container">
                    <input type="text" id="purchase-search" placeholder="ค้นหาสินค้า (พิมพ์ชื่อหรือรหัสสินค้า)">
                    <div class="search-results" id="purchase-search-results"></div>
                    <button type="button" class="btn qr-btn" onclick="simulateQRScan('purchase')" style="margin-top: 10px;">📱 QR Scan เพื่อเพิ่มสินค้า</button>
                </div>

                <div id="purchase-items"></div>

                <div class="total-section">
                    <div class="total-amount">
                        ยอดรวม: <span id="purchase-total">0.00</span> บาท
                    </div>
                    <button type="button" class="btn btn-success" onclick="confirmPurchase()" style="margin-top: 15px;">✅ ยืนยันการซื้อ</button>
                </div>
            </div>
        </div>

        <!-- รายงานสินค้าคงเหลือ -->
        <div id="stock-report" class="tab-content">
            <div class="card">
                <h3>📊 รายงานสินค้าคงเหลือ</h3>
                
                <div class="filters">
                    <button class="btn" onclick="sortStockReport('quantity-desc')">📈 เรียงจากมากไปน้อย</button>
                    <button class="btn btn-warning" onclick="filterLowStock()">⚠️ แสดงสินค้าที่ต่ำกว่าขั้นต่ำ</button>
                    <button class="btn" onclick="showAllStock()">👁️ แสดงทั้งหมด</button>
                </div>

                <div class="stat-cards">
                    <div class="stat-card">
                        <div class="stat-number" id="total-products">0</div>
                        <div class="stat-label">จำนวนสินค้าทั้งหมด</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number" id="low-stock-count">0</div>
                        <div class="stat-label">สินค้าที่ต่ำกว่าขั้นต่ำ</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number" id="total-stock-value">0</div>
                        <div class="stat-label">มูลค่าสต็อกรวม (บาท)</div>
                    </div>
                </div>

                <div class="table-container">
                    <table id="stock-report-table">
                        <thead>
                            <tr>
                                <th>รหัสสินค้า</th>
                                <th>ชื่อสินค้า</th>
                                <th>จำนวนคงเหลือ</th>
                                <th>หน่วย</th>
                                <th>ขั้นต่ำ</th>
                                <th>สถานะ</th>
                                <th>ที่เก็บ</th>
                                <th>มูลค่า (บาท)</th>
                            </tr>
                        </thead>
                        <tbody></tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- รายงานขาย -->
        <div id="sales-report" class="tab-content">
            <div class="card">
                <h3>💰 รายงานขาย</h3>
                
                <div class="filters">
                    <button class="btn" onclick="filterSalesReport('daily')">📅 รายวัน</button>
                    <button class="btn" onclick="filterSalesReport('monthly')">📊 รายเดือน</button>
                </div>

                <div class="stat-cards">
                    <div class="stat-card">
                        <div class="stat-number" id="total-sales-amount">0</div>
                        <div class="stat-label">ยอดขายรวม (บาท)</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number" id="total-sales-qty">0</div>
                        <div class="stat-label">จำนวนที่ขายรวม</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number" id="total-sales-orders">0</div>
                        <div class="stat-label">จำนวนบิลขาย</div>
                    </div>
                </div>

                <div class="table-container">
                    <table id="sales-report-table">
                        <thead>
                            <tr>
                                <th>วันที่/เดือน</th>
                                <th>เลขที่เอกสาร</th>
                                <th>จำนวนที่ขาย</th>
                                <th>ยอดขาย (บาท)</th>
                            </tr>
                        </thead>
                        <tbody></tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- รายงานซื้อ -->
        <div id="purchase-report" class="tab-content">
            <div class="card">
                <h3>🛒 รายงานซื้อ</h3>
                
                <div class="filters">
                    <button class="btn" onclick="filterPurchaseReport('daily')">📅 รายวัน</button>
                    <button class="btn" onclick="filterPurchaseReport('monthly')">📊 รายเดือน</button>
                </div>

                <div class="stat-cards">
                    <div class="stat-card">
                        <div class="stat-number" id="total-purchase-amount">0</div>
                        <div class="stat-label">ยอดซื้อรวม (บาท)</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number" id="total-purchase-qty">0</div>
                        <div class="stat-label">จำนวนที่ซื้อรวม</div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-number" id="total-purchase-orders">0</div>
                        <div class="stat-label">จำนวนใบสั่งซื้อ</div>
                    </div>
                </div>

                <div class="table-container">
                    <table id="purchase-report-table">
                        <thead>
                            <tr>
                                <th>วันที่/เดือน</th>
                                <th>เลขที่เอกสาร</th>
                                <th>จำนวนที่ซื้อ</th>
                                <th>ยอดซื้อ (บาท)</th>
                            </tr>
                        </thead>
                        <tbody></tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <script>
        // ข้อมูลในหน่วยความจำ
        let products = [];
        let salesHistory = [];
        let purchaseHistory = [];
        let salesCounter = 1;
        let purchaseCounter = 1;

        // เริ่มต้นด้วยข้อมูลตัวอย่าง
        function initSampleData() {
            const sampleProducts = [
                {
                    code: 'P001',
                    name: 'เสื้อยืดสีขาว',
                    stock: 25,
                    unit: 'ชิ้น',
                    sellPrice: 250,
                    buyPrice: 150,
                    minStock: 10,
                    location: 'คลังหลัก',
                    notes: 'สินค้าขายดี'
                },
                {
                    code: 'P002', 
                    name: 'กางเกงยีนส์',
                    stock: 5,
                    unit: 'ชิ้น',
                    sellPrice: 890,
                    buyPrice: 450,
                    minStock: 15,
                    location: 'หน้าร้าน',
                    notes: 'ต้องสั่งเพิ่ม'
                },
                {
                    code: 'P003',
                    name: 'รองเท้าผ้าใบ',
                    stock: 12,
                    unit: 'คู่',
                    sellPrice: 1200,
                    buyPrice: 800,
                    minStock: 8,
                    location: 'คลังสำรอง',
                    notes: ''
                }
            ];

            products = sampleProducts;
            updateProductsTable();
            updateStockReport();
            generateSalesDocNumber();
            generatePurchaseDocNumber();
        }

        // ฟังก์ชัน Tab
        function showTab(tabName) {
            // ซ่อน tab content ทั้งหมด
            document.querySelectorAll('.tab-content').forEach(content => {
                content.classList.remove('active');
            });
            
            // ลบ active จาก tab ทั้งหมด
            document.querySelectorAll('.tab').forEach(tab => {
                tab.classList.remove('active');
            });
            
            // แสดง tab ที่เลือก
            document.getElementById(tabName).classList.add('active');
            event.target.classList.add('active');
            
            // อัปเดตข้อมูลตาม tab
            if (tabName === 'stock-report') {
                updateStockReport();
            } else if (tabName === 'sales-report') {
                updateSalesReport();
            } else if (tabName === 'purchase-report') {
                updatePurchaseReport();
            }
        }

        // ฟังก์ชันการจัดการสินค้า
        document.getElementById('product-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const code = document.getElementById('product-code').value;
            const name = document.getElementById('product-name').value;
            const stock = parseInt(document.getElementById('product-stock').value) || 0;
            const unit = document.getElementById('product-unit').value;
            const sellPrice = parseFloat(document.getElementById('product-sell-price').value) || 0;
            const buyPrice = parseFloat(document.getElementById('product-buy-price').value) || 0;
            const minStock = parseInt(document.getElementById('product-min-stock').value) || 0;
            const location = document.getElementById('product-location').value;
            const notes = document.getElementById('product-notes').value;

            // ตรวจสอบว่ามีสินค้านี้อยู่แล้วหรือไม่
            const existingProductIndex = products.findIndex(p => p.code === code);
            
            if (existingProductIndex !== -1) {
                // อัปเดตสินค้าเดิม
                products[existingProductIndex] = {
                    code, name, stock, unit, sellPrice, buyPrice, minStock, location, notes
                };
                showAlert('product-alert', 'อัปเดตข้อมูลสินค้าเรียบร้อยแล้ว', 'success');
            } else {
                // เพิ่มสินค้าใหม่
                products.push({ code, name, stock, unit, sellPrice, buyPrice, minStock, location, notes });
                showAlert('product-alert', 'เพิ่มสินค้าใหม่เรียบร้อยแล้ว', 'success');
            }
            
            updateProductsTable();
            clearProductForm();
        });

        function clearProductForm() {
            document.getElementById('product-form').reset();
            document.getElementById('product-stock').value = '0';
            document.getElementById('product-min-stock').value = '10';
        }

        function editProduct(code) {
            const product = products.find(p => p.code === code);
            if (product) {
                document.getElementById('product-code').value = product.code;
                document.getElementById('product-name').value = product.name;
                document.getElementById('product-stock').value = product.stock;
                document.getElementById('product-unit').value = product.unit;
                document.getElementById('product-sell-price').value = product.sellPrice;
                document.getElementById('product-buy-price').value = product.buyPrice;
                document.getElementById('product-min-stock').value = product.minStock;
                document.getElementById('product-location').value = product.location;
                document.getElementById('product-notes').value = product.notes;
            }
        }

        function deleteProduct(code) {
            if (confirm('คุณต้องการลบสินค้านี้หรือไม่?')) {
                products = products.filter(p => p.code !== code);
                updateProductsTable();
                showAlert('product-alert', 'ลบสินค้าเรียบร้อยแล้ว', 'success');
            }
        }

        function updateProductsTable() {
            const tbody = document.querySelector('#products-table tbody');
            tbody.innerHTML = '';
            
            products.forEach(product => {
                const row = tbody.insertRow();
                row.innerHTML = `
                    <td>${product.code}</td>
                    <td>${product.name}</td>
                    <td>${product.stock}</td>
                    <td>${product.unit}</td>
                    <td>${product.sellPrice.toFixed(2)}</td>
                    <td>${product.buyPrice.toFixed(2)}</td>
                    <td>${product.location}</td>
                    <td>
                        <button class="btn" onclick="editProduct('${product.code}')">✏️ แก้ไข</button>
                        <button class="btn btn-danger" onclick="deleteProduct('${product.code}')">🗑️ ลบ</button>
                    </td>
                `;
            });
        }

        // ฟังก์ชันการขาย
        function generateSalesDocNumber() {
            const today = new Date();
            const dateStr = today.getFullYear().toString() + 
                           (today.getMonth() + 1).toString().padStart(2, '0') + 
                           today.getDate().toString().padStart(2, '0');
            const docNumber = `INV-${dateStr}-${salesCounter.toString().padStart(3, '0')}`;
            document.getElementById('sales-doc-number').textContent = docNumber;
            return docNumber;
        }

        let salesItems = [];

        // ค้นหาสินค้าสำหรับขาย
        document.getElementById('sales-search').addEventListener('input', function(e) {
            const searchTerm = e.target.value.toLowerCase();
            const resultsContainer = document.getElementById('sales-search-results');
            
            if (searchTerm.length < 1) {
                resultsContainer.style.display = 'none';
                return;
            }
            
            const filteredProducts = products.filter(p => 
                p.code.toLowerCase().includes(searchTerm) || 
                p.name.toLowerCase().includes(searchTerm)
            );
            
            if (filteredProducts.length > 0) {
                resultsContainer.innerHTML = filteredProducts.map(p => 
                    `<div class="search-result" onclick="addToSales('${p.code}')">${p.code} - ${p.name} (คงเหลือ: ${p.stock} ${p.unit})</div>`
                ).join('');
                resultsContainer.style.display = 'block';
            } else {
                resultsContainer.style.display = 'none';
            }
        });

        function addToSales(productCode) {
            const product = products.find(p => p.code === productCode);
            if (!product) return;
            
            // ตรวจสอบว่ามีสินค้านี้ในรายการแล้วหรือไม่
            const existingItem = salesItems.find(item => item.code === productCode);
            if (existingItem) {
                showAlert('sales-alert', 'สินค้านี้มีในรายการแล้ว', 'danger');
                return;
            }
            
            salesItems.push({
                code: product.code,
                name: product.name,
                sellPrice: product.sellPrice,
                quantity: 1,
                notes: ''
            });
            
            updateSalesItems();
            document.getElementById('sales-search').value = '';
            document.getElementById('sales-search-results').style.display = 'none';
        }

        function updateSalesItems() {
            const container = document.getElementById('sales-items');
            container.innerHTML = '';
            
            salesItems.forEach((item, index) => {
                const itemDiv = document.createElement('div');
                itemDiv.className = 'invoice-item';
                itemDiv.innerHTML = `
                    <div class="form-group">
                        <label>ชื่อสินค้า</label>
                        <input type="text" value="${item.name}" readonly>
                    </div>
                    <div class="form-group">
                        <label>ราคาขาย</label>
                        <input type="number" value="${item.sellPrice}" step="0.01" onchange="updateSalesItemPrice(${index}, this.value)">
                    </div>
                    <div class="form-group">
                        <label>จำนวน</label>
                        <input type="number" value="${item.quantity}" min="1" onchange="updateSalesItemQuantity(${index}, this.value)">
                    </div>
                    <div class="form-group">
                        <label>หมายเหตุ</label>
                        <input type="text" value="${item.notes}" onchange="updateSalesItemNotes(${index}, this.value)">
                    </div>
                    <div class="form-group">
                        <button class="btn btn-danger" onclick="removeSalesItem(${index})">🗑️ ลบ</button>
                    </div>
                `;
                container.appendChild(itemDiv);
            });
            
            updateSalesTotal();
        }

        function updateSalesItemPrice(index, price) {
            salesItems[index].sellPrice = parseFloat(price) || 0;
            updateSalesTotal();
        }

        function updateSalesItemQuantity(index, quantity) {
            const product = products.find(p => p.code === salesItems[index].code);
            const qty = parseInt(quantity) || 1;
            
            if (qty > product.stock) {
                showAlert('sales-alert', `สินค้า ${product.name} มีคงเหลือเพียง ${product.stock} ${product.unit}`, 'danger');
                event.target.value = product.stock;
                salesItems[index].quantity = product.stock;
            } else {
                salesItems[index].quantity = qty;
            }
            updateSalesTotal();
        }

        function updateSalesItemNotes(index, notes) {
            salesItems[index].notes = notes;
        }

        function removeSalesItem(index) {
            salesItems.splice(index, 1);
            updateSalesItems();
        }

        function updateSalesTotal() {
            const total = salesItems.reduce((sum, item) => sum + (item.sellPrice * item.quantity), 0);
            document.getElementById('sales-total').textContent = total.toFixed(2);
        }

        function confirmSale() {
            if (salesItems.length === 0) {
                showAlert('sales-alert', 'กรุณาเพิ่มสินค้าในรายการขาย', 'danger');
                return;
            }
            
            // ตรวจสอบสต็อก
            for (let item of salesItems) {
                const product = products.find(p => p.code === item.code);
                if (product.stock < item.quantity) {
                    showAlert('sales-alert', `สินค้า ${product.name} มีสต็อกไม่เพียงพอ`, 'danger');
                    return;
                }
            }
            
            // บันทึกการขาย
            const docNumber = document.getElementById('sales-doc-number').textContent;
            const total = parseFloat(document.getElementById('sales-total').textContent);
            const saleRecord = {
                docNumber: docNumber,
                date: new Date(),
                items: [...salesItems],
                total: total,
                totalQuantity: salesItems.reduce((sum, item) => sum + item.quantity, 0)
            };
            
            salesHistory.push(saleRecord);
            
            // อัปเดตสต็อก
            salesItems.forEach(item => {
                const product = products.find(p => p.code === item.code);
                product.stock -= item.quantity;
            });
            
            // รีเซ็ตข้อมูล
            salesItems = [];
            salesCounter++;
            updateSalesItems();
            generateSalesDocNumber();
            updateProductsTable();
            
            showAlert('sales-alert', `บันทึกการขายเรียบร้อยแล้ว เลขที่ ${docNumber}`, 'success');
        }

        // ฟังก์ชันการซื้อ
        function generatePurchaseDocNumber() {
            const today = new Date();
            const dateStr = today.getFullYear().toString() + 
                           (today.getMonth() + 1).toString().padStart(2, '0') + 
                           today.getDate().toString().padStart(2, '0');
            const docNumber = `PO-${dateStr}-${purchaseCounter.toString().padStart(3, '0')}`;
            document.getElementById('purchase-doc-number').textContent = docNumber;
            return docNumber;
        }

        let purchaseItems = [];

        // ค้นหาสินค้าสำหรับซื้อ
        document.getElementById('purchase-search').addEventListener('input', function(e) {
            const searchTerm = e.target.value.toLowerCase();
            const resultsContainer = document.getElementById('purchase-search-results');
            
            if (searchTerm.length < 1) {
                resultsContainer.style.display = 'none';
                return;
            }
            
            const filteredProducts = products.filter(p => 
                p.code.toLowerCase().includes(searchTerm) || 
                p.name.toLowerCase().includes(searchTerm)
            );
            
            if (filteredProducts.length > 0) {
                resultsContainer.innerHTML = filteredProducts.map(p => 
                    `<div class="search-result" onclick="addToPurchase('${p.code}')">${p.code} - ${p.name}</div>`
                ).join('');
                resultsContainer.style.display = 'block';
            } else {
                resultsContainer.style.display = 'none';
            }
        });

        function addToPurchase(productCode) {
            const product = products.find(p => p.code === productCode);
            if (!product) return;
            
            // ตรวจสอบว่ามีสินค้านี้ในรายการแล้วหรือไม่
            const existingItem = purchaseItems.find(item => item.code === productCode);
            if (existingItem) {
                showAlert('purchase-alert', 'สินค้านี้มีในรายการแล้ว', 'danger');
                return;
            }
            
            purchaseItems.push({
                code: product.code,
                name: product.name,
                buyPrice: product.buyPrice,
                quantity: 1,
                location: product.location,
                notes: ''
            });
            
            updatePurchaseItems();
            document.getElementById('purchase-search').value = '';
            document.getElementById('purchase-search-results').style.display = 'none';
        }

        function updatePurchaseItems() {
            const container = document.getElementById('purchase-items');
            container.innerHTML = '';
            
            purchaseItems.forEach((item, index) => {
                const itemDiv = document.createElement('div');
                itemDiv.className = 'invoice-item';
                itemDiv.innerHTML = `
                    <div class="form-group">
                        <label>ชื่อสินค้า</label>
                        <input type="text" value="${item.name}" readonly>
                    </div>
                    <div class="form-group">
                        <label>ราคาซื้อ</label>
                        <input type="number" value="${item.buyPrice}" step="0.01" onchange="updatePurchaseItemPrice(${index}, this.value)">
                    </div>
                    <div class="form-group">
                        <label>จำนวน</label>
                        <input type="number" value="${item.quantity}" min="1" onchange="updatePurchaseItemQuantity(${index}, this.value)">
                    </div>
                    <div class="form-group">
                        <label>ที่เก็บ</label>
                        <select onchange="updatePurchaseItemLocation(${index}, this.value)">
                            <option value="คลังหลัก" ${item.location === 'คลังหลัก' ? 'selected' : ''}>คลังหลัก</option>
                            <option value="คลังสำรอง" ${item.location === 'คลังสำรอง' ? 'selected' : ''}>คลังสำรอง</option>
                            <option value="หน้าร้าน" ${item.location === 'หน้าร้าน' ? 'selected' : ''}>หน้าร้าน</option>
                            <option value="โกดัง A" ${item.location === 'โกดัง A' ? 'selected' : ''}>โกดัง A</option>
                            <option value="โกดัง B" ${item.location === 'โกดัง B' ? 'selected' : ''}>โกดัง B</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>หมายเหตุ</label>
                        <input type="text" value="${item.notes}" onchange="updatePurchaseItemNotes(${index}, this.value)">
                    </div>
                    <div class="form-group">
                        <button class="btn btn-danger" onclick="removePurchaseItem(${index})">🗑️ ลบ</button>
                    </div>
                `;
                container.appendChild(itemDiv);
            });
            
            updatePurchaseTotal();
        }

        function updatePurchaseItemPrice(index, price) {
            purchaseItems[index].buyPrice = parseFloat(price) || 0;
            updatePurchaseTotal();
        }

        function updatePurchaseItemQuantity(index, quantity) {
            purchaseItems[index].quantity = parseInt(quantity) || 1;
            updatePurchaseTotal();
        }

        function updatePurchaseItemLocation(index, location) {
            purchaseItems[index].location = location;
        }

        function updatePurchaseItemNotes(index, notes) {
            purchaseItems[index].notes = notes;
        }

        function removePurchaseItem(index) {
            purchaseItems.splice(index, 1);
            updatePurchaseItems();
        }

        function updatePurchaseTotal() {
            const total = purchaseItems.reduce((sum, item) => sum + (item.buyPrice * item.quantity), 0);
            document.getElementById('purchase-total').textContent = total.toFixed(2);
        }

        function confirmPurchase() {
            if (purchaseItems.length === 0) {
                showAlert('purchase-alert', 'กรุณาเพิ่มสินค้าในรายการซื้อ', 'danger');
                return;
            }
            
            // บันทึกการซื้อ
            const docNumber = document.getElementById('purchase-doc-number').textContent;
            const total = parseFloat(document.getElementById('purchase-total').textContent);
            const purchaseRecord = {
                docNumber: docNumber,
                date: new Date(),
                items: [...purchaseItems],
                total: total,
                totalQuantity: purchaseItems.reduce((sum, item) => sum + item.quantity, 0)
            };
            
            purchaseHistory.push(purchaseRecord);
            
            // อัปเดตสต็อกและที่เก็บ
            purchaseItems.forEach(item => {
                const product = products.find(p => p.code === item.code);
                product.stock += item.quantity;
                product.location = item.location; // อัปเดตที่เก็บด้วย
                product.buyPrice = item.buyPrice; // อัปเดตราคาซื้อ
            });
            
            // รีเซ็ตข้อมูล
            purchaseItems = [];
            purchaseCounter++;
            updatePurchaseItems();
            generatePurchaseDocNumber();
            updateProductsTable();
            
            showAlert('purchase-alert', `บันทึกการซื้อเรียบร้อยแล้ว เลขที่ ${docNumber}`, 'success');
        }

        // ฟังก์ชันรายงาน
        function updateStockReport() {
            const tbody = document.querySelector('#stock-report-table tbody');
            tbody.innerHTML = '';
            
            let totalProducts = products.length;
            let lowStockCount = 0;
            let totalStockValue = 0;
            
            products.forEach(product => {
                const status = product.stock <= product.minStock ? 'ต่ำกว่าขั้นต่ำ' : 'ปกติ';
                const statusClass = product.stock <= product.minStock ? 'status-low' : 'status-normal';
                const stockValue = product.stock * product.buyPrice;
                
                if (product.stock <= product.minStock) {
                    lowStockCount++;
                }
                totalStockValue += stockValue;
                
                const row = tbody.insertRow();
                row.innerHTML = `
                    <td>${product.code}</td>
                    <td>${product.name}</td>
                    <td>${product.stock}</td>
                    <td>${product.unit}</td>
                    <td>${product.minStock}</td>
                    <td class="${statusClass}">${status}</td>
                    <td>${product.location}</td>
                    <td>${stockValue.toFixed(2)}</td>
                `;
            });
            
            // อัปเดต stat cards
            document.getElementById('total-products').textContent = totalProducts;
            document.getElementById('low-stock-count').textContent = lowStockCount;
            document.getElementById('total-stock-value').textContent = totalStockValue.toFixed(0);
        }

        function sortStockReport(type) {
            if (type === 'quantity-desc') {
                products.sort((a, b) => b.stock - a.stock);
            }
            updateStockReport();
        }

        function filterLowStock() {
            const tbody = document.querySelector('#stock-report-table tbody');
            tbody.innerHTML = '';
            
            const lowStockProducts = products.filter(p => p.stock <= p.minStock);
            
            lowStockProducts.forEach(product => {
                const stockValue = product.stock * product.buyPrice;
                const row = tbody.insertRow();
                row.innerHTML = `
                    <td>${product.code}</td>
                    <td>${product.name}</td>
                    <td>${product.stock}</td>
                    <td>${product.unit}</td>
                    <td>${product.minStock}</td>
                    <td class="status-low">ต่ำกว่าขั้นต่ำ</td>
                    <td>${product.location}</td>
                    <td>${stockValue.toFixed(2)}</td>
                `;
            });
        }

        function showAllStock() {
            updateStockReport();
        }

        function updateSalesReport() {
            const tbody = document.querySelector('#sales-report-table tbody');
            tbody.innerHTML = '';
            
            let totalSalesAmount = 0;
            let totalSalesQty = 0;
            let totalSalesOrders = salesHistory.length;
            
            salesHistory.forEach(sale => {
                totalSalesAmount += sale.total;
                totalSalesQty += sale.totalQuantity;
                
                const row = tbody.insertRow();
                row.innerHTML = `
                    <td>${sale.date.toLocaleDateString('th-TH')}</td>
                    <td>${sale.docNumber}</td>
                    <td>${sale.totalQuantity}</td>
                    <td>${sale.total.toFixed(2)}</td>
                `;
            });
            
            document.getElementById('total-sales-amount').textContent = totalSalesAmount.toFixed(0);
            document.getElementById('total-sales-qty').textContent = totalSalesQty;
            document.getElementById('total-sales-orders').textContent = totalSalesOrders;
        }

        function updatePurchaseReport() {
            const tbody = document.querySelector('#purchase-report-table tbody');
            tbody.innerHTML = '';
            
            let totalPurchaseAmount = 0;
            let totalPurchaseQty = 0;
            let totalPurchaseOrders = purchaseHistory.length;
            
            purchaseHistory.forEach(purchase => {
                totalPurchaseAmount += purchase.total;
                totalPurchaseQty += purchase.totalQuantity;
                
                const row = tbody.insertRow();
                row.innerHTML = `
                    <td>${purchase.date.toLocaleDateString('th-TH')}</td>
                    <td>${purchase.docNumber}</td>
                    <td>${purchase.totalQuantity}</td>
                    <td>${purchase.total.toFixed(2)}</td>
                `;
            });
            
            document.getElementById('total-purchase-amount').textContent = totalPurchaseAmount.toFixed(0);
            document.getElementById('total-purchase-qty').textContent = totalPurchaseQty;
            document.getElementById('total-purchase-orders').textContent = totalPurchaseOrders;
        }

        function filterSalesReport(type) {
            // สำหรับตัวอย่างนี้ จะแสดงข้อมูลเดิม
            updateSalesReport();
        }

        function filterPurchaseReport(type) {
            // สำหรับตัวอย่างนี้ จะแสดงข้อมูลเดิม
            updatePurchaseReport();
        }

        // ฟังก์ชัน QR Code จำลอง
        function simulateQRScan(type) {
            const sampleCodes = ['P001', 'P002', 'P003'];
            const randomCode = sampleCodes[Math.floor(Math.random() * sampleCodes.length)];
            
            if (type === 'product') {
                document.getElementById('product-code').value = randomCode;
            } else if (type === 'sales') {
                addToSales(randomCode);
            } else if (type === 'purchase') {
                addToPurchase(randomCode);
            }
            
            showAlert(type + '-alert', `สแกน QR Code เรียบร้อย: ${randomCode}`, 'success');
        }

        // ฟังก์ชันแสดงข้อความแจ้งเตือน
        function showAlert(containerId, message, type) {
            const container = document.getElementById(containerId);
            container.innerHTML = `
                <div class="alert alert-${type}">
                    ${message}
                </div>
            `;
            
            setTimeout(() => {
                container.innerHTML = '';
            }, 3000);
        }

        // ปิดผลการค้นหาเมื่อคลิกนอกกรอบ
        document.addEventListener('click', function(e) {
            if (!e.target.closest('.search-container')) {
                document.querySelectorAll('.search-results').forEach(el => {
                    el.style.display = 'none';
                });
            }
        });

        // เริ่มต้นแอปพลิเคชัน
        window.addEventListener('load', function() {
            initSampleData();
        });
    </script>
</body>
</html>11
