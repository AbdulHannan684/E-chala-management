<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Educators Campus PanoAqil - Fee Management</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary-color: #1a5f7a;
            --secondary-color: #159895;
            --accent-color: #57c5b6;
            --light-color: #f8f9fa;
            --dark-color: #343a40;
            --success-color: #28a745;
            --warning-color: #ffc107;
            --danger-color: #dc3545;
        }

        body {
            background-color: #f5f7fa;
            color: var(--dark-color);
            line-height: 1.6;
        }

        /* Header Styles */
        header {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 1.5rem 0;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .logo-section {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .logo {
            width: 70px;
            height: 70px;
            background-color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }

        .logo i {
            font-size: 2.2rem;
            color: var(--primary-color);
        }

        .school-info h1 {
            font-size: 1.8rem;
            margin-bottom: 5px;
        }

        .school-info p {
            font-size: 1rem;
            opacity: 0.9;
        }

        .motto {
            font-style: italic;
            border-left: 3px solid var(--accent-color);
            padding-left: 10px;
            margin-top: 5px;
        }

        /* Navigation */
        nav {
            background-color: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            padding: 10px 0;
        }

        nav ul {
            display: flex;
            justify-content: center;
            list-style: none;
            flex-wrap: wrap;
        }

        nav ul li {
            margin: 0 15px;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            padding: 8px 15px;
            border-radius: 4px;
            transition: background-color 0.3s;
        }

        nav ul li a:hover,
        nav ul li a.active {
            background-color: rgba(255, 255, 255, 0.2);
        }

        /* Main Content */
        main {
            padding: 30px 0;
            min-height: calc(100vh - 300px);
        }

        .page-title {
            text-align: center;
            margin-bottom: 30px;
            color: var(--primary-color);
            position: relative;
            padding-bottom: 10px;
        }

        .page-title:after {
            content: '';
            position: absolute;
            width: 100px;
            height: 3px;
            background-color: var(--accent-color);
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
        }

        /* Fee Form Styles */
        .form-container {
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
            padding: 30px;
            margin-bottom: 40px;
        }

        .form-title {
            color: var(--primary-color);
            margin-bottom: 25px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .form-title i {
            color: var(--secondary-color);
        }

        .form-row {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-bottom: 20px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
        }

        .form-group label {
            margin-bottom: 8px;
            font-weight: 600;
            color: var(--dark-color);
        }

        .form-control {
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-size: 1rem;
            transition: border 0.3s;
        }

        .form-control:focus {
            border-color: var(--accent-color);
            outline: none;
            box-shadow: 0 0 0 3px rgba(87, 197, 182, 0.2);
        }

        .btn {
            padding: 12px 25px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 600;
            font-size: 1rem;
            transition: all 0.3s;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .btn-primary {
            background-color: var(--primary-color);
            color: white;
        }

        .btn-primary:hover {
            background-color: #0d4d63;
            transform: translateY(-2px);
        }

        .btn-success {
            background-color: var(--success-color);
            color: white;
        }

        .btn-success:hover {
            background-color: #218838;
            transform: translateY(-2px);
        }

        .form-actions {
            display: flex;
            gap: 15px;
            margin-top: 25px;
            flex-wrap: wrap;
        }

        /* Fee Records Table */
        .table-container {
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
            padding: 25px;
            overflow-x: auto;
        }

        .table-title {
            color: var(--primary-color);
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .table-title i {
            color: var(--secondary-color);
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th {
            background-color: #f1f5f9;
            color: var(--primary-color);
            font-weight: 600;
            text-align: left;
            padding: 15px;
            border-bottom: 2px solid var(--accent-color);
        }

        td {
            padding: 15px;
            border-bottom: 1px solid #eee;
        }

        tr:hover {
            background-color: #f9f9f9;
        }

        .status-pending {
            color: var(--warning-color);
            font-weight: 600;
        }

        .status-paid {
            color: var(--success-color);
            font-weight: 600;
        }

        .actions {
            display: flex;
            gap: 10px;
        }

        .btn-sm {
            padding: 6px 12px;
            font-size: 0.85rem;
            border-radius: 4px;
        }

        .btn-warning {
            background-color: var(--warning-color);
            color: var(--dark-color);
        }

        .btn-danger {
            background-color: var(--danger-color);
            color: white;
        }

        .btn-info {
            background-color: var(--accent-color);
            color: white;
        }

        /* Summary Cards */
        .summary-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .card {
            background-color: white;
            border-radius: 10px;
            padding: 25px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
            display: flex;
            align-items: center;
            gap: 20px;
        }

        .card-icon {
            width: 70px;
            height: 70px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
        }

        .card-1 .card-icon {
            background-color: rgba(26, 95, 122, 0.1);
            color: var(--primary-color);
        }

        .card-2 .card-icon {
            background-color: rgba(40, 167, 69, 0.1);
            color: var(--success-color);
        }

        .card-3 .card-icon {
            background-color: rgba(255, 193, 7, 0.1);
            color: var(--warning-color);
        }

        .card-info h3 {
            font-size: 1.8rem;
            margin-bottom: 5px;
        }

        .card-info p {
            color: #666;
            font-size: 0.95rem;
        }

        /* Footer */
        footer {
            background-color: var(--dark-color);
            color: white;
            padding: 40px 0 20px;
            margin-top: 40px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 30px;
        }

        .footer-section h3 {
            font-size: 1.3rem;
            margin-bottom: 20px;
            color: var(--accent-color);
        }

        .footer-section p {
            margin-bottom: 15px;
        }

        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 15px;
        }

        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            text-decoration: none;
            transition: background-color 0.3s;
        }

        .social-links a:hover {
            background-color: var(--accent-color);
        }

        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.9rem;
            opacity: 0.8;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
                gap: 15px;
            }

            .logo-section {
                flex-direction: column;
                text-align: center;
            }

            nav ul {
                flex-direction: column;
                align-items: center;
                gap: 10px;
            }

            .form-row {
                grid-template-columns: 1fr;
            }

            .form-actions {
                flex-direction: column;
            }

            .btn {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo-section">
                    <div class="logo">
                        <i class="fas fa-graduation-cap"></i>
                    </div>
                    <div class="school-info">
                        <h1>THE EDUCATORS</h1>
                        <p> PanoAqil</p>
                        <p> A project of Beconhouse School System</p>

                        <p class="motto">Commitment, Quality, Dedication</p>
                    </div>
                </div>
                <div class="contact-info">
                    <div class="contact-item">
                        <i class="fas fa-phone"></i>
                        <span>+92173452225 / +92150136044 </span>
                    </div>
                    <div class="contact-item">
                        <i class="fas fa-envelope"></i>
                        <span>tepnlcampus@gmail.com</span>
                    </div>
                </div>
            </div>
        </div>
    </header>

    <!-- Navigation -->
    <nav>
        <div class="container">
            <ul>
                <li><a href="#" class="active"><i class="fas fa-home"></i> Home</a></li>
                <li><a href="#fee-form"><i class="fas fa-money-check-alt"></i> Fee Entry</a></li>
                <li><a href="#fee-records"><i class="fas fa-list-alt"></i> Fee Records</a></li>
                <li><a href="#"><i class="fas fa-info-circle"></i> About</a></li>
                <li><a href="#"><i class="fas fa-phone-alt"></i> Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="container">
        <h2 class="page-title">Fee Management System</h2>
        
        <!-- Summary Cards -->
        <div class="summary-cards">
            <div class="card card-1">
                <div class="card-icon">
                    <i class="fas fa-users"></i>
                </div>
                <div class="card-info">
                    <h3 id="totalStudents">0</h3>
                    <p>Total Students</p>
                </div>
            </div>
            <div class="card card-2">
                <div class="card-icon">
                    <i class="fas fa-check-circle"></i>
                </div>
                <div class="card-info">
                    <h3 id="totalPaid">Rs 0</h3>
                    <p>Total Paid Fees</p>
                </div>
            </div>
            <div class="card card-3">
                <div class="card-icon">
                    <i class="fas fa-exclamation-circle"></i>
                </div>
                <div class="card-info">
                    <h3 id="totalPending">Rs 0</h3>
                    <p>Total Pending Fees</p>
                </div>
            </div>
        </div>

        <!-- Fee Entry Form -->
        <div class="form-container" id="fee-form">
            <h3 class="form-title"><i class="fas fa-edit"></i> Student Fee Entry Form</h3>
            <form id="feeForm">
                <div class="form-row">
                    <div class="form-group">
                        <label for="studentName">Student Name *</label>
                        <input type="text" id="studentName" class="form-control" placeholder="Enter student name" required>
                    </div>
                    <div class="form-group">
                        <label for="fatherName">Father's Name *</label>
                        <input type="text" id="fatherName" class="form-control" placeholder="Enter father's name" required>
                    </div>
                    <div class="form-group">
                        <label for="caste">Caste</label>
                        <input type="text" id="caste" class="form-control" placeholder="Enter caste">
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label for="class">Class *</label>
                        <select id="class" class="form-control" required>
                            <option value="">Select Class</option>
                            <option value="P.G">P.G</option>
                            <option value="Nursery">Nursery</option>
                            <option value="K.G">K.G</option>
                            <option value="1st">1st</option>
                            <option value="2nd">2nd</option>
                            <option value="3rd">3rd</option>
                            <option value="4th">4th</option>
                            <option value="5th">5th</option>
                            <option value="6th">6th</option>
                            <option value="7th">7th</option>
                            <option value="8th">8th</option>
                            <option value="9th">9th</option>
                            <option value="10th">10th</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="month">Month *</label>
                        <select id="month" class="form-control" required>
                            <option value="">Select Month</option>
                            <option value="January">January</option>
                            <option value="February">February</option>
                            <option value="March">March</option>
                            <option value="April">April</option>
                            <option value="May">May</option>
                            <option value="June">June</option>
                            <option value="July">July</option>
                            <option value="August">August</option>
                            <option value="September">September</option>
                            <option value="October">October</option>
                            <option value="November">November</option>
                            <option value="December">December</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="year">Year *</label>
                        <select id="year" class="form-control" required>
                            <option value="">Select Year</option>
                            <option value="2023">2023</option>
                            <option value="2024">2024</option>
                            <option value="2025" selected>2025</option>
                            <option value="2026">2026</option>
                            <option value="2026">2027</option>

                        </select>
                    </div>
                </div>
                
                <div class="form-row">
                    <div class="form-group">
                        <label for="totalFee">Total Fee (Rs) *</label>
                        <input type="number" id="totalFee" class="form-control" placeholder="Enter total fee amount" min="0" required>
                    </div>
                    <div class="form-group">
                        <label for="paidFee">Paid Fee (Rs) *</label>
                        <input type="number" id="paidFee" class="form-control" placeholder="Enter paid fee amount" min="0" required>
                    </div>
                    <div class="form-group">
                        <label for="dueFee">Due Fee (Rs)</label>
                        <input type="number" id="dueFee" class="form-control" placeholder="Due fee" readonly>
                    </div>
                </div>
                
                <div class="form-actions">
                    <button type="submit" class="btn btn-primary"><i class="fas fa-save"></i> Save Fee Record</button>
                    <button type="button" class="btn btn-success" id="printReceiptBtn"><i class="fas fa-print"></i> Print Receipt</button>
                    <button type="reset" class="btn"><i class="fas fa-redo"></i> Reset Form</button>
                </div>
            </form>
        </div>

        <!-- Fee Records Table -->
        <div class="table-container" id="fee-records">
            <h3 class="table-title"><i class="fas fa-table"></i> Fee Records</h3>
            <div class="table-responsive">
                <table id="feeTable">
                    <thead>
                        <tr>
                            <th>S.No</th>
                            <th>Student Name</th>
                            <th>Father's Name</th>
                            <th>Caste</th>
                            <th>Class</th>
                            <th>Month</th>
                            <th>Total Fee</th>
                            <th>Paid Fee</th>
                            <th>Due Fee</th>
                            <th>Status</th>
                            <th>Actions</th>
                        </tr>
                    </thead>
                    <tbody id="feeTableBody">
                        <!-- Records will be added here by JavaScript -->
                    </tbody>
                </table>
            </div>
        </div>
    </main>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>THE EDUCATORS</h3>
                    <p><strong> PanoAqil</strong></p>
                    <p> The "Educators" aims for a quality learning experence for the students and quality training for the faculty by providing excellence in education within our Social-culture framework, bringing fourth benefit to students community and the country....</p>
                </div>
                
                <div class="footer-section">
                    <h3>Contact Info</h3>
                    <div class="contact-info">
                        <div class="contact-item">
                            <i class="fas fa-map-marker-alt"></i>
                            <span> Dua Chowk, Bhellar road PanoAqil Sindh </span>
                        </div>
                        <div class="contact-item">
                            <i class="fas fa-phone"></i>
                            <span>+92173452225 / +92150136044</span>
                        </div>
                        <div class="contact-item">
                            <i class="fas fa-envelope"></i>
                            <span>tepnlcampus@gmail.com</span>
                        </div>
                    </div>
                </div>
                
                <div class="footer-section">
                    <h3>Quick Links</h3>
                    <p><a href="#fee-form" style="color: white; text-decoration: none;">Fee Entry</a></p>
                    <p><a href="#fee-records" style="color: white; text-decoration: none;">Fee Records</a></p>
                    <p><a href="#" style="color: white; text-decoration: none;">School Calendar</a></p>
                    <p><a href="#" style="color: white; text-decoration: none;">Admissions</a></p>
                    
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; Created by: Abdul Hannan Arain. / choudaryabdulhannanarain2010@gmail.com</p>
            </div>
        </div>
    </footer>

    <script>
        // Sample data for initial display
        let feeRecords = [
            {
                id: 1,
                studentName: "Zainab Salam",
                fatherName: "Abdul Salam",
                caste: "Arain",
                class: "5th",
                month: "October",
                year: "2025",
                totalFee: 5000,
                paidFee: 5000,
                dueFee: 0
            },
            {
                id: 2,
                studentName: "Zoha",
                fatherName: "Abdul Rehman",
                caste: "Sheikh",
                class: "8th",
                month: "December",
                year: "2025",
                totalFee: 5000,
                paidFee: 3000,
                dueFee: 2000
            },
            {
                id: 3,
                studentName: "Bilal",
                fatherName: "Abrar",
                caste: "Arain",
                class: "7th",
                month: "November",
                year: "2025",
                totalFee: 3500,
                paidFee: 3500,
                dueFee: 0
            }
        ];

        // DOM elements
        const feeForm = document.getElementById('feeForm');
        const feeTableBody = document.getElementById('feeTableBody');
        const totalStudents = document.getElementById('totalStudents');
        const totalPaid = document.getElementById('totalPaid');
        const totalPending = document.getElementById('totalPending');
        const totalFeeInput = document.getElementById('totalFee');
        const paidFeeInput = document.getElementById('paidFee');
        const dueFeeInput = document.getElementById('dueFee');
        const printReceiptBtn = document.getElementById('printReceiptBtn');

        // Calculate due fee when total fee or paid fee changes
        totalFeeInput.addEventListener('input', calculateDueFee);
        paidFeeInput.addEventListener('input', calculateDueFee);

        function calculateDueFee() {
            const total = parseFloat(totalFeeInput.value) || 0;
            const paid = parseFloat(paidFeeInput.value) || 0;
            const due = total - paid;
            dueFeeInput.value = due >= 0 ? due : 0;
            
            // If paid is more than total, adjust paid value
            if (paid > total) {
                paidFeeInput.value = total;
                dueFeeInput.value = 0;
            }
        }

        // Handle form submission
        feeForm.addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Get form values
            const studentName = document.getElementById('studentName').value;
            const fatherName = document.getElementById('fatherName').value;
            const caste = document.getElementById('caste').value;
            const studentClass = document.getElementById('class').value;
            const month = document.getElementById('month').value;
            const year = document.getElementById('year').value;
            const totalFee = parseFloat(document.getElementById('totalFee').value);
            const paidFee = parseFloat(document.getElementById('paidFee').value);
            const dueFee = totalFee - paidFee;
            
            // Create new record
            const newRecord = {
                id: feeRecords.length > 0 ? Math.max(...feeRecords.map(r => r.id)) + 1 : 1,
                studentName,
                fatherName,
                caste,
                class: studentClass,
                month,
                year,
                totalFee,
                paidFee,
                dueFee: dueFee >= 0 ? dueFee : 0
            };
            
            // Add to records array
            feeRecords.push(newRecord);
            
            // Update table and summary
            updateFeeTable();
            updateSummary();
            
            // Reset form
            feeForm.reset();
            dueFeeInput.value = '';
            
            // Show success message
            alert(`Fee record for ${studentName} saved successfully!`);
        });

        // Update fee table with records
        function updateFeeTable() {
            feeTableBody.innerHTML = '';
            
            feeRecords.forEach((record, index) => {
                const status = record.dueFee === 0 ? 'Paid' : 'Pending';
                const statusClass = record.dueFee === 0 ? 'status-paid' : 'status-pending';
                
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${index + 1}</td>
                    <td>${record.studentName}</td>
                    <td>${record.fatherName}</td>
                    <td>${record.caste}</td>
                    <td>${record.class}</td>
                    <td>${record.month} ${record.year}</td>
                    <td>Rs ${record.totalFee}</td>
                    <td>Rs ${record.paidFee}</td>
                    <td>Rs ${record.dueFee}</td>
                    <td><span class="${statusClass}">${status}</span></td>
                    <td class="actions">
                        <button class="btn btn-sm btn-info" onclick="editRecord(${record.id})"><i class="fas fa-edit"></i></button>
                        <button class="btn btn-sm btn-danger" onclick="deleteRecord(${record.id})"><i class="fas fa-trash"></i></button>
                    </td>
                `;
                feeTableBody.appendChild(row);
            });
        }

        // Update summary cards
        function updateSummary() {
            // Total students
            totalStudents.textContent = feeRecords.length;
            
            // Total paid fees
            const totalPaidAmount = feeRecords.reduce((sum, record) => sum + record.paidFee, 0);
            totalPaid.textContent = `Rs ${totalPaidAmount}`;
            
            // Total pending fees
            const totalPendingAmount = feeRecords.reduce((sum, record) => sum + record.dueFee, 0);
            totalPending.textContent = `Rs ${totalPendingAmount}`;
        }

        // Edit record function
        function editRecord(id) {
            const record = feeRecords.find(r => r.id === id);
            if (record) {
                // Fill form with record data
                document.getElementById('studentName').value = record.studentName;
                document.getElementById('fatherName').value = record.fatherName;
                document.getElementById('caste').value = record.caste;
                document.getElementById('class').value = record.class;
                document.getElementById('month').value = record.month;
                document.getElementById('year').value = record.year;
                document.getElementById('totalFee').value = record.totalFee;
                document.getElementById('paidFee').value = record.paidFee;
                calculateDueFee();
                
                // Remove the record from array (will be re-added when saved)
                feeRecords = feeRecords.filter(r => r.id !== id);
                
                // Update table and summary
                updateFeeTable();
                updateSummary();
                
                // Scroll to form
                document.getElementById('fee-form').scrollIntoView({ behavior: 'smooth' });
                
                alert(`Editing record for ${record.studentName}. Make changes and click Save.`);
            }
        }

        // Delete record function
        function deleteRecord(id) {
            if (confirm('Are you sure you want to delete this record?')) {
                feeRecords = feeRecords.filter(r => r.id !== id);
                updateFeeTable();
                updateSummary();
                alert('Record deleted successfully!');
            }
        }

        // Print receipt function
        printReceiptBtn.addEventListener('click', function() {
            const studentName = document.getElementById('studentName').value;
            const fatherName = document.getElementById('fatherName').value;
            const studentClass = document.getElementById('class').value;
            const month = document.getElementById('month').value;
            const year = document.getElementById('year').value;
            const totalFee = document.getElementById('totalFee').value;
            const paidFee = document.getElementById('paidFee').value;
            const dueFee = dueFeeInput.value;
            
            if (!studentName || !fatherName || !studentClass || !month || !totalFee || !paidFee) {
                alert('Please fill all required fields before printing receipt.');
                return;
            }
            
            // Create receipt content
            const receiptContent = `
                <div style="padding: 20px; font-family: Arial, sans-serif; max-width: 500px;">
                    <h2 style="text-align: center; color: #1a5f7a;">THE EDUCATORS</h2>
                    <h3 style="text-align: center;">Campus PanoAqil</h3>
                    <p style="text-align: center;">Commitment, Quality, Dedication</p>
                    <hr style="border-top: 2px solid #1a5f7a; margin: 15px 0;">
                    <h3 style="text-align: center;">FEE RECEIPT</h3>
                    <hr style="border-top: 1px dashed #ccc; margin: 15px 0;">
                    
                    
                    <table style="width: 100%; margin-bottom: 20px;">
                        <tr>
                            <td><strong>Date:</strong></td>
                            <td>${new Date().toLocaleDateString()}</td>
                        </tr>
                        <tr>
                            <td><strong>Student Name:</strong></td>
                            <td>${studentName}</td>
                        </tr>
                        <tr>
                            <td><strong>Father's Name:</strong></td>
                            <td>${fatherName}</td>
                        </tr>
                        <tr>
                            <td><strong>Class:</strong></td>
                            <td>${studentClass}</td>
                        </tr>
                        <tr>
                            <td><strong>Month/Year:</strong></td>
                            <td>${month} ${year}</td>
                        </tr>
                    </table>
                    
                    <table style="width: 100%; border-collapse: collapse; margin-bottom: 20px;">
                        <tr style="background-color: #f1f5f9;">
                            <th style="padding: 10px; text-align: left;">Description</th>
                            <th style="padding: 10px; text-align: right;">Amount (Rs)</th>
                        </tr>
                        <tr>
                            <td style="padding: 10px; border-bottom: 1px solid #ddd;">Total Fee</td>
                            <td style="padding: 10px; text-align: right; border-bottom: 1px solid #ddd;">${totalFee}</td>
                        </tr>
                        <tr>
                            <td style="padding: 10px; border-bottom: 1px solid #ddd;">Paid Amount</td>
                            <td style="padding: 10px; text-align: right; border-bottom: 1px solid #ddd;">${paidFee}</td>
                        </tr>
                        <tr>
                            <td style="padding: 10px; border-bottom: 1px solid #ddd;">Due Amount</td>
                            <td style="padding: 10px; text-align: right; border-bottom: 1px solid #ddd;">${dueFee}</td>
                        </tr>
                    </table>
                    
                    <div style="text-align: center; margin-top: 30px;">
                        <p>_________________________</p>
                        <p>Authorized Signature</p>
                    </div>
                    
                    <div style="text-align: center; margin-top: 20px; font-size: 12px; color: #666;">
                        <p>Thank you for your payment!</p>
                        <p>THE EDUCATORS Campus PanoAqil</p>
                    </div>
                </div>
            `;
            
            // Open print window
            const printWindow = window.open('', '_blank', 'width=600,height=700');
            printWindow.document.write('<html><head><title>Fee Receipt</title></head><body>');
            printWindow.document.write(receiptContent);
            printWindow.document.write('</body></html>');
            printWindow.document.close();
            printWindow.focus();
            
            // Print after a short delay
            setTimeout(() => {
                printWindow.print();
            }, 500);
        });

        // Initialize the table and summary when page loads
        document.addEventListener('DOMContentLoaded', function() {
            updateFeeTable();
            updateSummary();
        });
    </script>
</body>
</html>
                                        
