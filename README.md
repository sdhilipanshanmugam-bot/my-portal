# my-portal<!DOCTYPE html>
<html lang="en">
<head>

    <meta charset="UTF-8">
    <title>Home Page</title>
</head>
<body>
    <h1>Welcome to My Portal</h1>
<a href="http://127.0.0.1:5500/New%20folder/index.html">College Admission Portal</a>

</body>
</html>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>College Admission System</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #26ce04 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
        }
        .header {
            background: rgb(0, 0, 0);
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(180, 178, 24, 0.1);
            margin-bottom: 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .header h1 {
            color: #667eea;
            font-size: 28px;
        }
        .user-info {
            display: flex;
            gap: 15px;
            align-items: center;
        }
        .btn-logout {
            background: #e74c3c;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
        }
        .btn-logout:hover {
            background: #c0392b;
        }
        .nav-tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            background: white;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        .tab-btn {
            background: #f0f0f0;
            color: #333;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            font-weight: 500;
            transition: 0.3s;
        }
        .tab-btn:hover, .tab-btn.active {
            background: #667eea;
            color: white;
        }
        .tab-content {
            display: none;
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        .tab-content.active {
            display: block;
        }
        .form-group {
            margin-bottom: 20px;
        }
        label {
            display: block;
            margin-bottom: 8px;
            color: #333;
            font-weight: 500;
        }
        input, textarea, select {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
            font-family: inherit;
        }
        input:focus, textarea:focus, select:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 5px rgba(102, 126, 234, 0.3);
        }
        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        .btn-primary {
            background: #667eea;
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 600;
            transition: 0.3s;
        }
        .btn-primary:hover {
            background: #5568d3;
        }
        .btn-secondary {
            background: #95a5a6;
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
            margin-right: 10px;
        }
        .btn-secondary:hover {
            background: #7f8c8d;
        }
        .table-container {
            overflow-x: auto;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }
        th, td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }
        th {
            background: #667eea;
            color: white;
            font-weight: 600;
        }
        tr:hover {
            background: #f9f9f9;
        }
        .status-badge {
            display: inline-block;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
        }
        .status-pending {
            background: #fff3cd;
            color: #856404;
        }
        .status-approved {
            background: #d4edda;
            color: #155724;
        }
        .status-rejected {
            background: #f8d7da;
            color: #721c24;
        }
        .alert {
            padding: 15px;
            border-radius: 5px;
            margin-bottom: 20px;
        }
        .alert-success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        .alert-error {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
        .action-buttons {
            display: flex;
            gap: 10px;
        }
        .btn-small {
            padding: 6px 12px;
            font-size: 12px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
        .btn-edit {
            background: #3498db;
            color: white;
        }
        .btn-delete {
            background: #e74c3c;
            color: white;
        }
        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.5);
        }
        .modal-content {
            background-color: white;
            margin: 5% auto;
            padding: 30px;
            border-radius: 10px;
            width: 90%;
            max-width: 600px;
            box-shadow: 0 4px 20px rgba(0,0,0,0.3);
        }
        .close {
            color: #aaa;
            float: right;
            font-size: 28px;
            font-weight: bold;
            cursor: pointer;
        }
        .close:hover {
            color: #000;
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Header -->
        <div class="header">
            <h1>🎓 College Admission System</h1>
            <div class="user-info">
                <span id="userName">Student Name</span>
                <button class="btn-logout" onclick="logout()">Logout</button>
            </div>
        </div>

        <!-- Navigation Tabs -->
        <div class="nav-tabs">
            <button class="tab-btn active" onclick="switchTab('dashboard')">Dashboard</button>
            <button class="tab-btn" onclick="switchTab('application')">Application</button>
            <button class="tab-btn" onclick="switchTab('documents')">Documents</button>
            <button class="tab-btn" onclick="switchTab('track')">Track Status</button>
            <button class="tab-btn" onclick="switchTab('results')">Results</button>
        </div>

        <!-- Dashboard Tab -->
        <div id="dashboard" class="tab-content active">
            <h2>Dashboard</h2>
            <div class="form-row" style="margin-top: 30px;">
                <div style="background: #e8f4f8; padding: 20px; border-radius: 8px;">
                    <h3 style="color: #667eea; margin-bottom: 10px;">Applications</h3>
                    <p style="font-size: 24px; font-weight: bold;" id="appCount">0</p>
                </div>
                <div style="background: #f0e8f8; padding: 20px; border-radius: 8px;">
                    <h3 style="color: #667eea; margin-bottom: 10px;">Status</h3>
                    <p style="font-size: 18px; font-weight: bold;" id="appStatus">Pending</p>
                </div>
            </div>
        </div>

        <!-- Application Tab -->
        <div id="application" class="tab-content">
            <h2>New Application</h2>
            <div id="appAlert" class="alert" style="display:none;"></div>
            <form id="appForm" onsubmit="submitApplication(event)">
                <div class="form-row">
                    <div class="form-group">
                        <label>Full Name *</label>
                        <input type="text" name="fullName" required>
                    </div>
                    <div class="form-group">
                        <label>Email *</label>
                        <input type="email" name="email" required>
                    </div>
                </div>

                <div class="form-row">
                    <div class="form-group">
                        <label>Date of Birth *</label>
                        <input type="date" name="dob" required>
                    </div>
                    <div class="form-group">
                        <label>Phone Number *</label>
                        <input type="tel" name="phone" required>
                    </div>
                </div>

                <div class="form-group">
                    <label>Current School/College *</label>
                    <input type="text" name="school" required>
                </div>

                <div class="form-row">
                    <div class="form-group">
                        <label>Class/Year *</label>
                        <select name="year" required>
                            <option>-- Select --</option>
                            <option>10th</option>
                            <option>12th</option>
                            <option>Graduation</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label>Board/University *</label>
                        <input type="text" name="board" required>
                    </div>
                </div>

                <div class="form-row">
                    <div class="form-group">
                        <label>Aggregate Marks/CGPA *</label>
                        <input type="number" name="marks" step="0.01" required>
                    </div>
                    <div class="form-group">
                        <label>Program Applying For *</label>
                        <select name="program" required>
                            <option>-- Select --</option>
                            <option>B.E Computer Science</option>
                            <option>B.E Mechanical</option>
                            <option>B.E Civil</option>
                            <option>B.Sc Physics</option>
                            <option>B.Sc Chemistry</option>
                            <option>BBA</option>
                        </select>
                    </div>
                </div>

                <div class="form-group">
                    <label>Address *</label>
                    <textarea name="address" rows="3" required></textarea>
                </div>

                <div class="form-group">
                    <label>Additional Information</label>
                    <textarea name="remarks" rows="4" placeholder="Enter any additional information..."></textarea>
                </div>

                <div style="display: flex; gap: 10px;">
                    <button type="submit" class="btn-primary">Submit Application</button>
                    <button type="reset" class="btn-secondary">Clear</button>
                </div>
            </form>
        </div>

        <!-- Documents Tab -->
        <div id="documents" class="tab-content">
            <h2>Upload Documents</h2>
            <div id="docAlert" class="alert" style="display:none;"></div>
            <form id="docForm" onsubmit="uploadDocument(event)">
                <div class="form-group">
                    <label>Document Type *</label>
                    <select name="docType" required>
                        <option>-- Select --</option>
                        <option>10th Mark Sheet</option>
                        <option>12th Mark Sheet</option>
                        <option>Degree Certificate</option>
                        <option>Character Certificate</option>
                        <option>ID Proof</option>
                        <option>Address Proof</option>
                        <option>Photo</option>
                    </select>
                </div>

                <div class="form-group">
                    <label>Upload File * (PDF, JPG, PNG - Max 5MB)</label>
                    <input type="file" name="file" accept=".pdf,.jpg,.jpeg,.png" required>
                </div>

                <button type="submit" class="btn-primary">Upload Document</button>
            </form>

            <h3 style="margin-top: 40px;">Uploaded Documents</h3>
            <div class="table-container">
                <table id="docTable">
                    <thead>
                        <tr>
                            <th>Document Type</th>
                            <th>Upload Date</th>
                            <th>Status</th>
                            <th>Action</th>
                        </tr>
                    </thead>
                    <tbody id="docBody">
                    </tbody>
                </table>
            </div>
        </div>

        <!-- Track Status Tab -->
        <div id="track" class="tab-content">
            <h2>Application Status</h2>
            <div class="table-container">
                <table id="statusTable">
                    <thead>
                        <tr>
                            <th>Application ID</th>
                            <th>Program</th>
                            <th>Applied Date</th>
                            <th>Status</th>
                            <th>Remarks</th>
                        </tr>
                    </thead>
                    <tbody id="statusBody">
                    </tbody>
                </table>
            </div>
        </div>

        <!-- Results Tab -->
        <div id="results" class="tab-content">
            <h2>Admission Results</h2>
            <div class="table-container">
                <table id="resultsTable">
                    <thead>
                        <tr>
                            <th>Application ID</th>
                            <th>Program</th>
                            <th>Result</th>
                            <th>Merit Position</th>
                            <th>Counselling Date</th>
                        </tr>
                    </thead>
                    <tbody id="resultsBody">
                    </tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- View Document Modal -->
    <div id="docModal" class="modal">
        <div class="modal-content">
            <span class="close" onclick="closeModal()">&times;</span>
            <h2>Document Details</h2>
            <p id="modalDocName"></p>
            <p id="modalDocDate"></p>
            <button class="btn-primary" onclick="downloadDoc()">Download</button>
            <button class="btn-secondary" onclick="closeModal()">Close</button>
        </div>
    </div>

    <script>
        // Initialize data storage
        let applicationsData = [];
        let documentsData = [];

        // Load data from localStorage
        window.onload = function() {
            loadData();
            displayDashboard();
        };

        function loadData() {
            applicationsData = JSON.parse(localStorage.getItem('applications')) || [];
            documentsData = JSON.parse(localStorage.getItem('documents')) || [];
        }

        function saveData() {
            localStorage.setItem('applications', JSON.stringify(applicationsData));
            localStorage.setItem('documents', JSON.stringify(documentsData));
        }

        // Tab Switching
        function switchTab(tabName) {
            const tabs = document.querySelectorAll('.tab-content');
            const buttons = document.querySelectorAll('.tab-btn');
            
            tabs.forEach(tab => tab.classList.remove('active'));
            buttons.forEach(btn => btn.classList.remove('active'));
            
            document.getElementById(tabName).classList.add('active');
            event.target.classList.add('active');

            if (tabName === 'track') loadApplicationStatus();
            if (tabName === 'documents') loadDocumentsTable();
            if (tabName === 'results') loadResults();
        }

        // Dashboard
        function displayDashboard() {
            document.getElementById('appCount').textContent = applicationsData.length;
            const status = applicationsData.length > 0 ? applicationsData[applicationsData.length - 1].status : 'No Application';
            document.getElementById('appStatus').textContent = status;
        }

        // Submit Application
        function submitApplication(e) {
            e.preventDefault();
            const form = e.target;
            const formData = new FormData(form);
            
            const app = {
                id: 'APP' + Date.now(),
                fullName: formData.get('fullName'),
                email: formData.get('email'),
                dob: formData.get('dob'),
                phone: formData.get('phone'),
                school: formData.get('school'),
                year: formData.get('year'),
                board: formData.get('board'),
                marks: formData.get('marks'),
                program: formData.get('program'),
                address: formData.get('address'),
                remarks: formData.get('remarks'),
                appliedDate: new Date().toLocaleDateString(),
                status: 'Submitted'
            };

            applicationsData.push(app);
            saveData();

            showAlert('appAlert', 'Application submitted successfully! Your Application ID is: ' + app.id, 'success');
            form.reset();
            setTimeout(() => displayDashboard(), 500);
        }

        // Upload Document
        function uploadDocument(e) {
            e.preventDefault();
            const form = e.target;
            const formData = new FormData(form);
            
            const doc = {
                id: 'DOC' + Date.now(),
                docType: formData.get('docType'),
                uploadDate: new Date().toLocaleDateString(),
                status: 'Pending Verification',
                fileName: formData.get('file').name
            };

            documentsData.push(doc);
            saveData();

            showAlert('docAlert', 'Document uploaded successfully!', 'success');
            form.reset();
            loadDocumentsTable();
        }

        function loadDocumentsTable() {
            const tbody = document.getElementById('docBody');
            tbody.innerHTML = '';

            documentsData.forEach(doc => {
                const row = `<tr>
                    <td>${doc.docType}</td>
                    <td>${doc.uploadDate}</td>
                    <td><span class="status-badge status-pending">${doc.status}</span></td>
                    <td><button class="btn-small btn-edit" onclick="viewDoc('${doc.id}')">View</button></td>
                </tr>`;
                tbody.innerHTML += row;
            });
        }

        function viewDoc(docId) {
            const doc = documentsData.find(d => d.id === docId);
            if (doc) {
                document.getElementById('modalDocName').textContent = 'Document: ' + doc.docType;
                document.getElementById('modalDocDate').textContent = 'Uploaded: ' + doc.uploadDate;
                document.getElementById('docModal').style.display = 'block';
            }
        }

        function closeModal() {
            document.getElementById('docModal').style.display = 'none';
        }

        function downloadDoc() {
            alert('Document download initiated!');
        }

        // Load Application Status
        function loadApplicationStatus() {
            const tbody = document.getElementById('statusBody');
            tbody.innerHTML = '';

            applicationsData.forEach(app => {
                const statusClass = app.status === 'Submitted' ? 'status-pending' : 
                                   app.status === 'Approved' ? 'status-approved' : 'status-rejected';
                const row = `<tr>
                    <td>${app.id}</td>
                    <td>${app.program}</td>
                    <td>${app.appliedDate}</td>
                    <td><span class="status-badge ${statusClass}">${app.status}</span></td>
                    <td>${app.remarks || 'N/A'}</td>
                </tr>`;
                tbody.innerHTML += row;
            });
        }

        // Load Results
        function loadResults() {
            const tbody = document.getElementById('resultsBody');
            tbody.innerHTML = '';

            const approvedApps = applicationsData.filter(app => app.status === 'Approved');
            
            approvedApps.forEach((app, index) => {
                const row = `<tr>
                    <td>${app.id}</td>
                    <td>${app.program}</td>
                    <td><span class="status-badge status-approved">SELECTED</span></td>
                    <td>${index + 1}</td>
                    <td>${new Date(Date.now() + 7 * 24 * 60 * 60 * 1000).toLocaleDateString()}</td>
                </tr>`;
                tbody.innerHTML += row;
            });

            if (approvedApps.length === 0) {
                tbody.innerHTML = '<tr><td colspan="5" style="text-align: center; color: #999;">No results available yet</td></tr>';
            }
        }

        // Show Alert
        function showAlert(elementId, message, type) {
            const alert = document.getElementById(elementId);
            alert.className = 'alert alert-' + type;
            alert.textContent = message;
            alert.style.display = 'block';
            
            setTimeout(() => {
                alert.style.display = 'none';
            }, 5000);
        }

        // Logout
        function logout() {
            if (confirm('Are you sure you want to logout?')) {
                window.location.href = 'login.html';
            }
        }

        // Close modal when clicking outside
        window.onclick = function(event) {
            const modal = document.getElementById('docModal');
            if (event.target == modal) {
                modal.style.display = 'none';
            }
        };
    </script>
</body>
</html>
