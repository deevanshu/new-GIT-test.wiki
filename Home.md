
<!DOCTYPE HTML>
<html>
	<head>
		<title>Simple Stylesheet</title>
		<style>
			body{
				background-color: #99FF99;
			}
			h1.fred{
				color: blue;
				background-color: #d8a29b;
				font-family: "Book Antiqua", Times, serif;
				border: thin groove #33FF39;
			}
			h2{
				color: green;
				margin-left:50%;
			}
			.myid{
				text-align: right;
				color: purple;
			}
			.myid2{
				align: right;
			}
		</style>
	</head>
	<body>
		<h1 class="fred">Simple Stylesheet</h1>
		<p>The first paragraph is left alterned.
		<p style="margin-left: 10%; border: ridge; background: #FF33CC">
		But the paragraph undergoes some fairly radical alternations.</p>
		<p>We have an altered paragraph.</p>
		<h2>Here's a heading</h2>

		<p class="myid">Followed by Some Text</p>
		<h3 class="myid">Another Heading</h3>
		
		<p class="myid2">A label</p>
		<p style="margin-left: 30%; color: blue">
		And finally some text in the middle of the screen. Possibly running on a for bit.</p>
	</body>
</html>
