# Assignment-6html
Form
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Registration Form</title>
    <style>
        /* Basic inline styles to mimic the image's appearance */
        body {
            font-family: Arial, sans-serif;
            background-color: #f7e6e6; /* Light pink background */
            display: flex;
            justify-content: center;
            align-items: flex-start;
            padding: 20px;
        }

        .form-container {
            background-color: #f7e6e6; /* Keeping the same light pink for the container area */
            padding: 30px;
            width: 100%;
            max-width: 600px;
            border-radius: 5px;
        }

        h2 {
            text-align: center;
            margin-bottom: 20px;
        }

        .form-group {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }

        .form-group label {
            width: 150px;
            flex-shrink: 0;
            margin-right: 10px;
        }

        .form-group input[type="text"],
        .form-group input[type="email"],
        .form-group input[type="password"],
        .form-group textarea,
        .form-group select {
            flex-grow: 1;
            padding: 8px;
            border: 1px solid #ccc;
            border-radius: 3px;
        }

        .date-group {
            display: flex;
            gap: 5px;
            align-items: center;
            flex-grow: 1;
        }

        .date-group select {
            padding: 8px;
            border: 1px solid #ccc;
            border-radius: 3px;
        }

        .name-group {
            display: flex;
            gap: 10px;
            flex-grow: 1;
        }

        .name-group input {
            flex-grow: 1;
        }

        .radio-group, .checkbox-group {
            display: flex;
            gap: 20px;
        }

        .checkbox-group label {
            width: auto;
            margin-right: 0;
        }

        .checkbox-group input[type="checkbox"] {
            margin-right: 5px;
        }

        .button-group {
            text-align: center;
            margin-top: 20px;
        }

        .button-group button {
            padding: 10px 20px;
            background-color: #777; /* A neutral color for the button */
            color: white;
            border: none;
            border-radius: 3px;
            cursor: pointer;
        }
    </style>
</head>
<body>

<div class="form-container">
    <h2>Student Registration Form</h2>
    <form action="#" method="post" enctype="multipart/form-data">
        <div class="form-group">
            <label for="roll_no">Roll no. :</label>
            <input type="text" id="roll_no" name="roll_no">
        </div>

        <div class="form-group">
            <label>Student name :</label>
            <div class="name-group">
                <input type="text" name="first_name" placeholder="First Name">
                <input type="text" name="last_name" placeholder="Last Name">
            </div>
        </div>

        <div class="form-group">
            <label for="father_name">Father's name :</label>
            <input type="text" id="father_name" name="father_name">
        </div>

        <div class="form-group">
            <label>Date of birth :</label>
            <div class="date-group">
                <select name="dob_day">
                    <option value="">Day</option>
                    </select>
                <select name="dob_month">
                    <option value="">Month</option>
                    </select>
                <select name="dob_year">
                    <option value="">Year</option>
                    </select>
                <span>(DD-MM-YYYY)</span>
            </div>
        </div>

        <div class="form-group">
            <label for="mobile_no">Mobile no. :</label>
            <div class="name-group" style="gap: 5px; flex-grow: 1;">
                <input type="text" value="+91" style="width: 50px; flex-grow: 0;">
                <input type="text" id="mobile_no" name="mobile_no" style="flex-grow: 1;">
            </div>
        </div>

        <div class="form-group">
            <label for="email_id">Email id :</label>
            <input type="email" id="email_id" name="email_id">
        </div>

        <div class="form-group">
            <label for="password">Password :</label>
            <input type="password" id="password" name="password">
        </div>

        <div class="form-group">
            <label>Gender :</label>
            <div class="radio-group">
                <input type="radio" id="male" name="gender" value="male">
                <label for="male">Male</label>
                <input type="radio" id="female" name="gender" value="female">
                <label for="female">Female</label>
            </div>
        </div>

        <div class="form-group">
            <label>Department :</label>
            <div class="checkbox-group">
                <input type="checkbox" id="cse" name="department[]" value="CSE">
                <label for="cse">CSE</label>
                <input type="checkbox" id="it" name="department[]" value="IT">
                <label for="it">IT</label>
                <input type="checkbox" id="ece" name="department[]" value="ECE">
                <label for="ece">ECE</label>
                <input type="checkbox" id="civil" name="department[]" value="Civil">
                <label for="civil">Civil</label>
                <input type="checkbox" id="mech" name="department[]" value="Mech">
                <label for="mech">Mech</label>
            </div>
        </div>

        <div class="form-group">
            <label for="course">Course :</label>
            <select id="course" name="course">
                <option value="">Select Current Course's</option>
                <option value="B.Tech">B.Tech</option>
                <option value="M.Tech">M.Tech</option>
                <option value="MCA">MCA</option>
                </select>
        </div>

        <div class="form-group">
            <label for="student_photo">Student photo :</label>
            <input type="file" id="student_photo" name="student_photo">
        </div>

        <div class="form-group">
            <label for="city">City :</label>
            <input type="text" id="city" name="city">
        </div>

        <div class="form-group" style="align-items: flex-start;">
            <label for="address">Address :</label>
            <textarea id="address" name="address" rows="3"></textarea>
        </div>

        <div class="button-group">
            <button type="submit">Register</button>
        </div>
    </form>
</div>

</body>
</html>

