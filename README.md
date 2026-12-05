<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Binjawood Pvt. Ltd.</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            width: 100%;
            min-height: 100vh;
            overflow: hidden;
            background-image: url("logo1.jpg");
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;
            font-family: Arial, sans-serif;
        }

        /* Dark overlay */
        body::before {
            content: "";
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.25);
        }

        /* Full screen stamp */
        .stamp {
            position: fixed;
            inset: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 2;
            pointer-events: none;
            padding: 16px;
        }

        .stamp-text {
            color: rgba(255, 0, 0, 0.75);
            font-size: clamp(25px, 6vw, 85px);
            font-weight: 900;
            text-transform: uppercase;
            text-align: center;
            border: 8px solid rgba(255, 0, 0, 0.75);
            padding: 25px 35px;
            transform: rotate(-15deg);
            letter-spacing: 4px;
            text-shadow: 2px 2px 3px rgba(0,0,0,0.3);
            box-shadow: 0 0 5px rgba(255,0,0,0.4);
        }

        .stamp-text span {
            display: block;
            font-size: 0.55em;
            margin-top: 12px;
        }
    </style>
</head>

<body>
    <div class="stamp">
        <div class="stamp-text">
            THIS SITE IS TAKEN
            <span>BY BINJAWOOD PVT. LTD.</span>
        </div>
    </div>
</body>
</html>
