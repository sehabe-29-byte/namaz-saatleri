# namaz-saatleri
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Namaz Saatleri + Sayaç + Dualar</title>
<style>
  body { 
    font-family: 'Arial', 'Helvetica', sans-serif; 
    background: #f5f5f5; 
    padding: 20px; 
    margin: 0;
  }
  .container { 
    max-width: 500px; 
    margin: 100px auto 20px auto; 
    background: white; 
    padding: 20px; 
    border-radius: 10px; 
    box-shadow: 0 5px 15px rgba(0,0,0,0.1); 
    position: relative; 
  }
  select { 
    width: 100%; 
    padding: 10px; 
    margin-bottom: 20px; 
    border-radius: 5px; 
    border: 1px solid #ccc; 
  }
  ul { list-style: none; padding: 0; width: 100%; }
  li { padding: 8px 0; border-bottom: 1px solid #eee; }
  h2 { text-align: center; margin-bottom: 20px; }

  .countdown { 
    position: fixed; 
    top: 20px; 
    left: 50%; 
    transform: translateX(-50%); 
    background: #0077cc; 
    color: white; 
    padding: 12px 20px; 
    border-radius: 10px; 
    font-weight: bold; 
    font-size: 16px;
    text-align: center;
    z-index: 1000; 
  }

  .internet-note {
    text-align:center; 
    margin-top:20px; 
    color:#555; 
    font-size:14px;
  }

  /* Modal (Açılır pencere) stilleri */
  .modal {
    display: none; 
    position: fixed; 
    z-index: 2000; 
    left: 0;
    top: 0;
    width: 100%; 
    height: 100%; 
    overflow: auto; 
    background-color: rgba(0,0,0,0.5); 
  }
  .modal-content {
    background-color: #fefefe;
    margin: 10% auto; 
    padding: 20px;
    border: 1px solid #888;
    width: 90%; 
    max-width: 400px;
    border-radius: 10px;
    position: relative;

    max-height: 70vh;      
    overflow-y: auto;       
    box-sizing: border-box; 
  }
  .close {
    color: #aaa;
    float: right;
    font-size: 24px;
    font-weight: bold;
    cursor: pointer;
  }
  .close:hover {
    color: black;
  }

  .dualar h3 {
    margin-top: 15px;
    margin-bottom: 5px;
    color: #0077cc;
  }
</style>
</head>
<body>
<div class="countdown" id="countdown">Sayaç: --:--:--</div>

<div class="container">
  <h2>Namaz Saatleri</h2>
  <select id="citySelect">
    <option value="">Konum Seçiniz</option>
  </select>

  <ul id="prayerTimes">
    <li>Seçilen konumun namaz vakitleri burada gözükecek.</li>
  </ul>

  <p class="internet-note">
    ⚠️ İnternete bağlı değilseniz güncel namaz saatlerini göremezsiniz.
  </p>

  <!-- Namaz Duaları Butonu -->
  <button id="duaBtn" style="width:100%; padding:10px; margin-top:20px; border-radius:5px; background:#0077cc; color:white; border:none; cursor:pointer;">Namaz Duaları</button>
</div>

<!-- Modal -->
<div id="duaModal" class="modal">
  <div class="modal-content">
    <span class="close">&times;</span>
    <p style="font-size:14px; font-style:italic; color:#555; margin-bottom:10px;">
      Not: Her rekatın başında Fatiha Suresi okunur. Rükû ve Secde duaları her namaz için ortaktır. Namaz sonu duaları tüm namazlarda genellikle aynıdır.
    </p>
    <div class="dualar">
      <h3>1️⃣ Fatiha Suresi (Her rekatın başında okunur)</h3>
      <p><strong>Arapça:</strong></p>
      <p>
        بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ<br>
        الْحَمْدُ لِلَّهِ رَبِّ الْعَالَمِينَ<br>
        الرَّحْمَٰنِ الرَّحِيمِ<br>
        مَالِكِ يَوْمِ الدِّينِ<Br>
        إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ<Br>
        اهْدِنَا الصِّرَاطَ الْمُسْتَقِيمَ<Br>
        صِرَاطَ الَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ الْمَغْضُوبِ عَلَيْهِمْ وَلاَ الضَّالِّينَ
      </p>
      <p><strong>Türkçe Anlamı:</strong><br>
        Rahmân ve Rahîm Allah’ın adıyla. Hamd, âlemlerin Rabbi Allah’a mahsustur.<br>
        Rahmân ve Rahîmdir.<br>
        Din gününün sahibidir.<br>
        Yalnız sana ibadet eder ve yalnız senden yardım dileriz.<br>
        Bizi doğru yola ilet,<br>
        kendilerine nimet verdiklerinin yoluna, gazaba uğrayanların ve sapmışların yoluna değil.
      </p>

      <h3>2️⃣ Rükû ve Secde Duaları</h3>
      <p><strong>Rükû:</strong> سُبْحَانَ رَبِّيَ الْعَظِيمِ <br><strong>Anlamı:</strong> Ben büyük olan Rabbimi tesbih ederim.</p>
      <p><strong>Secde:</strong> سُبْحَانَ رَبِّيَ الْأَعْلَى <br><strong>Anlamı:</strong> Ben en yüce olan Rabbimi tesbih ederim.</p>

      <h3>3️⃣ Namaz Sonu Duaları (Kapanışta okunur)</h3>
      <p><strong>Salavat:</strong> اللهم صل على محمد وعلى آل محمد <br><strong>Anlamı:</strong> Allah’ım, Muhammed’e ve onun ailesine salât eyle.</p>
      <p><strong>Rabbena:</strong> رَبَّنَا آتِنَا فِي الدُّنْيَا حَسَنَةً وَفِي الآخِرَةِ حَسَنَةً وَقِنَا عَذَابَ النَّارِ <br><strong>Anlamı:</strong> Rabbimiz! Bize dünyada ve ahirette iyilik ver, bizi cehennem azabından koru.</p>
    </div>
  </div>
</div>

<script>
// Türkiye şehirleri alfabetik
const cities = {
  "Adana": {lat: 37.0, lon: 35.3213},
  "Adıyaman": {lat: 37.7648, lon: 38.2763},
  "Afyonkarahisar": {lat: 38.7638, lon: 30.5401},
  "Ağrı": {lat: 39.7191, lon: 43.0503},
  "Aksaray": {lat: 38.368, lon: 34.036},
  "Amasya": {lat: 40.6521, lon: 35.8353},
  "Ankara": {lat: 39.9334, lon: 32.8597},
  "Antalya": {lat: 36.8841, lon: 30.7056},
  "Ardahan": {lat: 41.110, lon: 42.702},
  "Artvin": {lat: 41.1828, lon: 41.8183},
  "Aydın": {lat: 37.856, lon: 27.8458},
  "Balıkesir": {lat: 39.6484, lon: 27.8826},
  "Bartın": {lat: 41.635, lon: 32.337},
  "Batman": {lat: 37.881, lon: 41.135},
  "Bayburt": {lat: 40.255, lon: 40.224},
  "Bilecik": {lat: 40.150, lon: 29.982},
  "Bingöl": {lat: 38.884, lon: 40.496},
  "Bitlis": {lat: 38.398, lon: 42.123},
  "Bolu": {lat: 40.735, lon: 31.611},
  "Burdur": {lat: 37.720, lon: 30.290},
  "Bursa": {lat: 40.195, lon: 29.060},
  "Çanakkale": {lat: 40.155, lon: 26.414},
  "Çankırı": {lat: 40.601, lon: 33.613},
  "Çorum": {lat: 40.549, lon: 34.953},
  "Denizli": {lat: 37.776, lon: 29.086},
  "Diyarbakır": {lat: 37.914, lon: 40.230},
  "Düzce": {lat: 40.843, lon: 31.156},
  "Edirne": {lat: 41.677, lon: 26.555},
  "Elazığ": {lat: 38.681, lon: 39.222},
  "Erzincan": {lat: 39.748, lon: 39.492},
  "Erzurum": {lat: 39.902, lon: 41.270},
  "Eskişehir": {lat: 39.776, lon: 30.520},
  "Gaziantep": {lat: 37.066, lon: 37.383},
  "Giresun": {lat: 40.912, lon: 38.389},
  "Gümüşhane": {lat: 40.460, lon: 39.480},
  "Hakkari": {lat: 37.574, lon: 43.740},
  "Hatay": {lat: 36.202, lon: 36.160},
  "Iğdır": {lat: 39.888, lon: 44.004},
  "Isparta": {lat: 37.764, lon: 30.556},
  "İstanbul": {lat: 41.0082, lon: 28.9784},
  "İzmir": {lat: 38.4237, lon: 27.1428},
  "Kahramanmaraş": {lat: 37.585, lon: 36.937},
  "Karabük": {lat: 41.205, lon: 32.621},
  "Karaman": {lat: 37.181, lon: 33.215},
  "Kars": {lat: 40.603, lon: 43.094},
  "Kastamonu": {lat: 41.378, lon: 33.782},
  "Kayseri": {lat: 38.731, lon: 35.478},
  "Kilis": {lat: 36.718, lon: 37.121},
  "Kırıkkale": {lat: 39.846, lon: 33.515},
  "Kırklareli": {lat: 41.735, lon: 27.225},
  "Kırşehir": {lat: 39.143, lon: 34.165},
  "Kocaeli": {lat: 40.765, lon: 29.940},
  "Konya": {lat: 37.872, lon: 32.493},
  "Kütahya": {lat: 39.424, lon: 29.983},
  "Malatya": {lat: 38.355, lon: 38.309},
  "Manisa": {lat: 38.619, lon: 27.428},
  "Mardin": {lat: 37.312, lon: 40.735},
  "Mersin": {lat: 36.812, lon: 34.641},
  "Muğla": {lat: 37.215, lon: 28.363},
  "Muş": {lat: 38.743, lon: 41.506},
  "Nevşehir": {lat: 38.624, lon: 34.714},
  "Niğde": {lat: 37.966, lon: 34.681},
  "Ordu": {lat: 40.983, lon: 37.876},
  "Osmaniye": {lat: 37.074, lon: 36.238},
  "Rize": {lat: 41.020, lon: 40.523},
  "Sakarya": {lat: 40.778, lon: 30.403},
  "Samsun": {lat: 41.286, lon: 36.33},
  "Siirt": {lat: 37.936, lon: 41.935},
  "Sinop": {lat: 42.023, lon: 35.155},
  "Sivas": {lat: 39.747, lon: 37.017},
  "Şanlıurfa": {lat: 37.167, lon: 38.795},
  "Şırnak": {lat: 37.503, lon: 42.454},
  "Tekirdağ": {lat: 40.978, lon: 27.515},
  "Tokat": {lat: 40.313, lon: 36.554},
  "Trabzon": {lat: 41.001, lon: 39.717},
  "Tunceli": {lat: 39.109, lon: 39.548},
  "Uşak": {lat: 38.675, lon: 29.406},
  "Van": {lat: 38.501, lon: 43.420},
  "Yalova": {lat: 40.655, lon: 29.276},
  "Yozgat": {lat: 39.818, lon: 34.814},
  "Zonguldak": {lat: 41.456, lon: 31.798}
};

// Şehirleri alfabetik sıraya göre ekle
const citySelectElem = document.getElementById('citySelect');
Object.keys(cities).sort().forEach(city=>{
  const option = document.createElement('option');
  option.value = city;
  option.textContent = city;
  citySelectElem.appendChild(option);
});

const countdownElem = document.getElementById('countdown');
const prayerTimes = document.getElementById('prayerTimes');
let countdownInterval;

async function fetchPrayerTimes(city) {
  const {lat, lon} = cities[city];
  try {
    const res = await fetch(`https://api.aladhan.com/v1/timings?latitude=${lat}&longitude=${lon}&method=13`);
    const data = await res.json();
    return data.data.timings;
  } catch(err) {
    alert("Namaz vakitleri alınamadı. Lütfen internet bağlantınızı kontrol edin.");
    return null;
  }
}

function updatePrayerList(times) {
  prayerTimes.innerHTML = '';
  const names = {Fajr:'İmsak', Sunrise:'Güneş', Dhuhr:'Öğle', Asr:'İkindi', Maghrib:'Akşam', Isha:'Yatsı'};
  for(const key in names){
    const li = document.createElement('li');
    li.textContent = `${names[key]}: ${times[key]}`;
    prayerTimes.appendChild(li);
  }
}

function getNextPrayerTime(times){
  const now = new Date();
  const names = {Fajr:'İmsak', Sunrise:'Güneş', Dhuhr:'Öğle', Asr:'İkindi', Maghrib:'Akşam', Isha:'Yatsı'};
  let nextTime = null, nextName='';
  for(const key in names){
    const [h,m] = times[key].split(':');
    const prayerDate = new Date(now.getFullYear(), now.getMonth(), now.getDate(), parseInt(h), parseInt(m));
    if(prayerDate>now){
      nextTime = prayerDate;
      nextName = names[key];
      break;
    }
  }
  if(!nextTime){
    const [h,m] = times['Fajr'].split(':');
    nextTime = new Date(now.getFullYear(), now.getMonth(), now.getDate()+1, parseInt(h), parseInt(m));
    nextName = 'İmsak';
  }
  return {nextTime, nextName};
}

function startCountdown(times){
  if(countdownInterval) clearInterval(countdownInterval);
  countdownInterval = setInterval(()=>{
    const next = getNextPrayerTime(times);
    const diff = next.nextTime - new Date();
    const h = Math.floor(diff/(1000*60*60));
    const m = Math.floor((diff%(1000*60*60))/(1000*60));
    const s = Math.floor((diff%(1000*60))/1000);
    countdownElem.textContent = `Bir sonraki namaza (${next.nextName}) kalan süre: ${h.toString().padStart(2,'0')}:${m.toString().padStart(2,'0')}:${s.toString().padStart(2,'0')}`;
  },1000);
}

citySelectElem.addEventListener('change', async()=>{
  const city = citySelectElem.value;
  if(city){
    const times = await fetchPrayerTimes(city);
    if(times){
      updatePrayerList(times);
      startCountdown(times);
    }
  }
});

// Modal
const modal = document.getElementById("duaModal");
const btn = document.getElementById("duaBtn");
const span = document.getElementsByClassName("close")[0];

btn.onclick = function() { modal.style.display = "block"; }
span.onclick = function() { modal.style.display = "none"; }
window.onclick = function(event) { if(event.target == modal){ modal.style.display = "none"; } }

</script>
</body>
</html>
