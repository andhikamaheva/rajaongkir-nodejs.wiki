
<a name="usage"></a>
Dalam RajaOngkir NodeJS terdapat 3 jenis API yang dapat digunakan yaitu **Starter, Basic, dan Pro** sesuai dengan [dokumentasi](http://rajaongkir.com/dokumentasi) RajaOngkir.com.
Untuk menjalankan masing - masing API tersebut Anda dapat menggunakan perintah sebagai berikut : 

### Starter
```javascript
var RajaOngkir = require('rajaongkir-nodejs').Starter('apiKey');
```
Tipe akun **Starter** memiliki beberapa fitur antara lain : 
* <code>getProvinces()</code> , untuk menampilkan seluruh Provinsi 
* <code>getProvince(idProvinsi)</code> , untuk menampilkan Provinsi berdasarkan ID / parameter ID
* <code>getCities()</code> , untuk menampilkan seluruh Kota
* <code>getCity(idKota)</code> , untuk menampilkan Kota berdasarkan ID / Parameter ID
* <code>getJNECost(params)</code> , untuk menampilkan biaya pengiriman Kurir JNE
* <code>getPOSCost(params)</code> , untuk menampilkan biaya pengiriman Kurir POS
* <code>getTIKICost(params)</code> , untuk menampilkan biaya pengiriman Kurir TIKI


### Basic
```javascript
var RajaOngkir = require('rajaongkir-nodejs').Basic('apiKey');
```

### Pro
```javascript
var RajaOngkir = require('rajaongkir-nodejs').Pro('apiKey');
```
