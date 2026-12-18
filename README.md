<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>JIYO TRADE CALC V4 - USD/IDR</title>
<style>
    * { box-sizing: border-box; }
  body { font-family: sans-serif; background: #0a0e17; color: white; padding: 15px; margin: 0; }
  .card { background: #161d2e; padding: 20px; border-radius: 20px; max-width: 450px; margin: auto; border: 1px solid #2a3550; }
  h2 { text-align: center; margin: 0 0 5px; }
  p.sub { text-align: center; color: #888; font-size: 13px; margin: 0 0 20px; }
  label { font-size: 13px; color: #aaa; }
  input, select { width: 100%; padding: 13px; margin: 6px 0 12px; border-radius: 10px; border: 1px solid #2a3550; background: #0f1522; color: white; font-size: 16px; }
  .row { display: flex; gap: 10px; }
  .row > div { flex: 1; }
  button { width: 100%; padding: 15px; background: #00ff88; border: none; border-radius: 12px; font-size: 18px; font-weight: bold; color: #000; margin-top: 5px; }
  .hasil { background: #0f1522; padding: 16px; border-radius: 12px; margin-top: 15px; line-height: 1.7; font-size: 15px; display: none; }
  .green { color: #00ff88; font-weight: bold; }
  .red { color: #ff4444; font-weight: bold; }
  .yellow { color: #ffcc00; font-weight: bold; }
  .box2 { display: flex; gap: 10px; margin-top: 10px; }
  .mini { flex: 1; background: #1a2338; padding: 12px; border-radius: 10px; text-align: center; }
  .mini small { color: #888; font-size: 11px; }
  .liq-box { background: #3a1111; border: 1px solid #ff4444; padding: 14px; border-radius: 12px; margin-top: 12px; text-align: center; display: none; }
  .liq-safe { background: #0f2a1a; border: 1px solid #00ff88; padding: 14px; border-radius: 12px; margin-top: 12px; text-align: center; display: none; }
  .kurs-info { text-align:center; font-size:12px; color:#888; margin-top:8px; }
</style>
</head>
<body>

<div class="card">
<h2>🚀 JIYO TRADE CALC V4</h2>
<p class="sub">USD / IDR - Nggak kecampur lagi!</p>

<label>Mata Uang</label>
<select id="mataUang" onchange="gantiMataUang()">
<option value="IDR">🇮🇩 Rupiah (Rp) - Buat koin Rupiah</option>
<option value="USD" selected>🇺🇸 Dollar ($) - Buat BTC / Crypto</option>
</select>

<label id="labelModal">Modal Lo ($)</label>
<input type="number" id="modal" value="5">

<div class="row">
<div>
<label id="labelBeli">Harga Beli (Entry)</label>
<input type="number" id="beli" value="44717">
</div>
<div>
<label>Leverage</label>
<select id="lev">
<option value="1">1x (Spot)</option>
<option value="5" selected>5x</option>
<option value="10">10x</option>
<option value="20">20x</option>
<option value="50">50x</option>
<option value="100">100x</option>
</select>
</div>
</div>

<div class="row">
<div>
<label>Target Jual (TP)</label>
<input type="number" id="jual" value="45500">
</div>
<div>
<label>Stop Loss (SL)</label>
<input type="number" id="sl" value="44300">
</div>
</div>

<label>Fee (%) - pake titik ya, contoh 0.1</label>
<input type="number" id="fee" value="0.1">

<button onclick="hitung()">HITUNG SEKARANG ⚡</button>

<div class="hasil" id="hasil"></div>
<div class="liq-box" id="liq-danger"></div>
<div class="liq-safe" id="liq-safe"></div>

<div class="box2">
<div class="mini"><small>KOIN DAPET</small><br><b id="m-koin">-</b></div>
<div class="mini"><small>RISK : REWARD</small><br><b id="m-rr">-</b></div>
<div class="mini"><small>STATUS</small><br><b id="m-status">-</b></div>
</div>
<p class="kurs-info" id="kursInfo">Kurs: $1 = Rp 18.413</p>
</div>

<script>
let KURS = 18413;

function gantiMataUang() {
  let mata = document.getElementById('mataUang').value;
  let labelModal = document.getElementById('labelModal');
  if (mata === 'USD') {
    labelModal.innerText = 'Modal Lo ($)';
    document.getElementById('modal').value = 5;
    document.getElementById('beli').value = 44717;
    document.getElementById('jual').value = 45500;
    document.getElementById('sl').value = 44300;
  } else {
    labelModal.innerText = 'Modal Lo (Rp)';
    document.getElementById('modal').value = 100000;
    document.getElementById('beli').value = 1000;
    document.getElementById('jual').value = 1200;
    document.getElementById('sl').value = 950;
  }
}

function formatUang(n, mata) {
  if (mata === 'USD') return '$ ' + n.toLocaleString('en-US', {maximumFractionDigits: 2});
  return 'Rp ' + Math.round(n).toLocaleString('id-ID');
}

function hitung() {
  let mata = document.getElementById('mataUang').value;
  let modal = Number(document.getElementById('modal').value);
  let beli = Number(document.getElementById('beli').value);
  let jual = Number(document.getElementById('jual').value);
  let sl = Number(document.getElementById('sl').value);
  let lev = Number(document.getElementById('lev').value);
  let feePersen = Number(document.getElementById('fee').value);

  let modalEfektif = modal * lev;
  let koin = modalEfektif / beli;
  let fee = modalEfektif * (feePersen/100) * 2;

  let untungBersih = ((jual - beli) * koin) - fee;
  let persenUntung = (untungBersih / modal) * 100;
  let rugiBersih = ((sl - beli) * koin) - fee;
  let persenRugi = (rugiBersih / modal) * 100;
  let rr = Math.abs(persenUntung / persenRugi);
  let status = rr >= 2 ? "✅ LAYAK ENTRY" : rr >= 1 ? "⚠️ PAS-PASAN" : "❌ JANGAN ENTRY";

  let liq = beli * (1 - 1/lev);
  let jarakLiq = ((beli - liq) / beli * 100).toFixed(1);

  // Info konversi
  let konversi = "";
  if (mata === 'USD') {
    konversi = "<br><small style='color:#888'>= Rp " + Math.round(untungBersih * KURS).toLocaleString('id-ID') + " kalo TP kena | Rp " + Math.round(rugiBersih * KURS).toLocaleString('id-ID') + " kalo SL kena</small>";
  }

  document.getElementById('hasil').style.display = 'block';
  document.getElementById('hasil').innerHTML =
    "Modal Efektif ("+lev+"x): " + formatUang(modalEfektif, mata) + "<br>" +
    "Fee: " + formatUang(fee, mata) + "<br><br>" +
    "<span class='green'>✅ TP KENA: +" + formatUang(untungBersih, mata) + " (" + persenUntung.toFixed(1) + "%)</span><br>" +
    "<span class='red'>🛑 SL KENA: " + formatUang(rugiBersih, mata) + " (" + persenRugi.toFixed(1) + "%)</span>" + konversi + "<br><br>" +
    "<span class='yellow'>💀 Harga Likuidasi: " + liq.toLocaleString('en-US') + " (Turun " + jarakLiq + "% dari Entry lo udah hangus!)</span>";

  document.getElementById('m-koin').innerText = koin.toFixed(5);
  document.getElementById('m-rr').innerText = "1 : " + rr.toFixed(2);
  document.getElementById('m-status').innerText = status;

  let danger = document.getElementById('liq-danger');
  let safe = document.getElementById('liq-safe');
  if (sl <= liq) {
    danger.style.display = 'block';
    safe.style.display = 'none';
    danger.innerHTML = "🚨 BAHAYA! SL lo ("+sl.toLocaleString('en-US')+") dibawah Likuidasi ("+liq.toLocaleString('en-US')+")! Lo bakal ke-liquid dulu!";
  } else {
    safe.style.display = 'block';
    danger.style.display = 'none';
    safe.innerHTML = "✅ AMAN! SL lo ("+sl.toLocaleString('en-US')+") masih diatas Likuidasi ("+liq.toLocaleString('en-US')+").";
  }
}
</script>
</body>
</html>
