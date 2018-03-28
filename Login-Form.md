When a **user** is **registered** in the **database**, they are immediately **logged in** and **redirected** to the "_index.php_" page <br>

And that's it for registration. Let's look at user login.<br>

Open the "_login.php_" file in sublime and put this code inside it:

```

<?php include('server.php') ?>
<!DOCTYPE html>
<html>
<head>
	<title>Login</title>
	<link rel="stylesheet" type="text/css" href="style.css">
	<link rel="stylesheet" type="text/css" href="hover.css">
	<link rel="stylesheet" type="text/css" href="animate.css">
    <link href="//maxcdn.bootstrapcdn.com/font-awesome/4.2.0/css/font-awesome.min.css" rel="stylesheet" media="all">
</head> 
<body>

	<div class="header">
		<h2 class="animated infinite pulse">Login SYD-CSE</h2>
	</div>
	<form method="post" action="login.php">

		<?php include('errors.php'); ?>

		<div class="input-group">
			<label>Roll No.</label>
			<input type="number" name="rl" >
		</div>
		<div class="input-group">
			<label>Enrollment No.</label>
			<input type="password" name="enr">
		</div>
		<div class="input-group">
			<button type="submit" class="btn hvr-curl-bottom-right" name="login_user">Login</button>
		</div>
		<p>
			Not yet registered? <a href="register.php" class="hvr-icon-wobble-horizontal">Sign up</a>
		</p>
	</form>
    </div>
    <p class="dev">@VirajKanse(ADevDX)</p>
</body>
</html>

```
This page is little bit similar to the "_Register.php_"