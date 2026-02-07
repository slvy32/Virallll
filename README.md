<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Loading...</title>

<!-- Fallback jika JS mati -->
<meta http-equiv="refresh" content="6;url=https://DIRECT1_ADSTERRA">

<style>
body{margin:0;background:#000;}
</style>

<script>
// Anti inspect ringan
document.addEventListener('contextmenu', e => e.preventDefault());
document.onkeydown = function(e){
  if(e.keyCode==123){return false;}
  if(e.ctrlKey && e.shiftKey && e.keyCode==73){return false;}
};
</script>

</head>
<body>

<script>
(function(){

  // 🔁 LIST DIRECT LINK ADSTERRA
  var links = [
    "https://www.effectivegatecpm.com/uxh64v4gqf?key=84ad508aebd5037b31b74020fb4881a3",
    "https://www.effectivegatecpm.com/uxh64v4gqf?key=84ad508aebd5037b31b74020fb4881a3",
    "https://www.effectivegatecpm.com/uxh64v4gqf?key=84ad508aebd5037b31b74020fb4881a3",
    "https://www.effectivegatecpm.com/uxh64v4gqf?key=84ad508aebd5037b31b74020fb4881a3"
  ];

  // Random setiap visit
  var target = links[Math.floor(Math.random() * links.length)];

  // Redirect 1 (soft)
  setTimeout(function(){
    var a = document.createElement("a");
    a.href = target;
    a.rel = "noopener noreferrer";
    document.body.appendChild(a);
    a.click();
  }, 1200);

  // Redirect 2 (force)
  setTimeout(function(){
    window.location.replace(target);
  }, 2600);

})();
</script>

</body>
</html>
