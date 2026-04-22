<!DOCTYPE html>
<html>
<head>
<title>アトラク待ち時間</title>

<style>
body{
  font-family:"Trebuchet MS";
  background:linear-gradient(#e6f7ff,#ffe6f2);
  text-align:center;
}
h1{color:#3399ff;text-shadow:2px 2px white;}

.card{
  background:white;
  width:350px;
  margin:auto;
  padding:30px;
  border-radius:30px;
  box-shadow:0 0 20px rgba(0,0,0,0.2);
}

.time{
  font-size:55px;
  color:#ff4da6;
}
</style>
</head>

<body>

<h1>🎠 アトラクション待ち時間</h1>

<div class="card">
  <div class="time" id="wait">-- 分</div>
</div>

<script>
function updateWait(){
  const wait = localStorage.getItem("waitTime");
  document.getElementById("wait").innerHTML =
    wait ? wait + " 分" : "0 分";
}

updateWait();
setInterval(updateWait,2000);
</script>

</body>
</html>
