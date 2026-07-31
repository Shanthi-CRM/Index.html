<!DOCTYPE html>
<html>
<head>
    <title>Dashboard</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #f4f6f9;
            margin: 0;
            padding: 0;
        }

        .dashboard {
            width: 90%;
            margin: 50px auto;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 30px;
        }

        .menu {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
        }

        .btn {
            display: block;
            padding: 20px;
            background: #007bff;
            color: white;
            text-decoration: none;
            border-radius: 10px;
            font-size: 18px;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover {
            background: #0056b3;
            transform: translateY(-3px);
        }

        .green {
            background: #28a745;
        }

        .green:hover {
            background: #1e7e34;
        }

        .orange {
            background: #fd7e14;
        }

        .orange:hover {
            background: #c65d00;
        }

        .red {
            background: #dc3545;
        }

        .red:hover {
            background: #a71d2a;
        }
    </style>
</head>

<body>

<div class="dashboard">

    <h1>Admin Dashboard</h1>

    <div class="menu">

        <a href="Clients.html" class="btn">
            Clients
        </a>

        <a href="IB-Clients.html" class="btn green">
            IB Clients
        </a>

        <a href="wallet-balance.html" class="btn">
            Wallet Balance
        
        </a>

    </div>

</div>

</body>
</html>
