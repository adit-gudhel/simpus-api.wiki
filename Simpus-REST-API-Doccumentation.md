## SIMPUS REST API
Resource dalam REST API ini terdiri dari 4 Modules :
* Pasien
* Pelayanan / Kunjungan
* Penyakit
* Obat
    
##### Basic Usage :
`BASE_URL API` : http://simpus.kotabogor.go.id/simpus-bogortimur/api/   
     
###### Pasien
***

1. **Rekap jumlah pasien per hari**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pasien/:date`
  * Method: GET
  * Parameter : `:date` : dd-mm-yyyy
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pasien/26-05-2015`
2. **Rekap jumlah pasien per bulan**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pasien/month/:month/:year`
  * Method: GET
  * Parameter : `:month` : 1-12, `:year` : tahun (4 digit)
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pasien/month/05/2015`
3. **Rekap jumlah pasien per tahun**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pasien/year/:year`
  * Method: GET
  * Parameter : `:year` : tahun (4 digit)
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pasien/year/2015`  

  
###### Pelayanan / Kunjungan
***

1. **Rekap jumlah pelayanan/kunjungan per hari**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pelayanan/:date`
  * Method: GET
  * Parameter : `:date` : dd-mm-yyyy
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pelayanan/26-05-2015`
2. **Rekap jumlah pelayanan/kunjungan per bulan**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pelayanan/month/:month/:year`
  * Method: GET
  * Parameter : `:month` : 1-12, `:year` : tahun (4 digit)
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pelayanan/month/05/2015`
3. **Rekap jumlah pelayanan/kunjungan per tahun**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pelayanan/year/:year`
  * Method: GET
  * Parameter : `:year` : tahun (4 digit)
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/pelayanan/year/2015`

  
###### Penyakit
***

1. **Rekap jumlah penyakit per hari**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/penyakit/icd/:kd_icd/date/:date`
  * Method: GET
  * Parameter : `:kd_icd` : kode ICD X, `:date` : dd-mm-yyyy
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/penyakit/icd/A01.0/date/26-05-2015`
2. **Rekap jumlah penyakit per bulan**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/penyakit/icd/:kd_icd/month/:month/:year`
  * Method: GET
  * Parameter : `:kd_icd` : kode ICD X, `:month` : 1-12, `:year` : tahun (4 digit)
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/penyakit/icd/A01.0/month/05/2015`
3. **Rekap jumlah penyakit per tahun**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/penyakit/icd/:kd_icd/year/:year`
  * Method: GET
  * Parameter : `:kd_icd` : kode ICD X, `:year` : tahun (4 digit)
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/penyakit/icd/A01.0/year/2015`

  
###### Obat
***

1. **Rekap jumlah obat per hari**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/obat/kode_obat/:kd_obat/date/:date`
  * Method: GET
  * Parameter : `:kd_obat` : kode obat, `:date` : dd-mm-yyyy`
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/obat/kode_obat/OBT-A-001/date/26-05-2015`
2. **Rekap jumlah obat per bulan**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/obat/kode_obat/:kd_obat/month/:month/:year`
  * Method: GET
  * Parameter : `:kd_obat` : kode obat, `:month` : 1-12, `:year` : tahun (4 digit)
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/obat/kode_obat/OBT-A-001/month/05/2015`
3. **Rekap jumlah obat per tahun**  
  * URL : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/obat/kode_obat/:kd_obat/year/:year`
  * Method: GET
  * Parameter : `:kd_obat` : kode obat, `:year` : tahun (4 digit)
  * Example : `http://simpus.kotabogor.go.id/simpus-bogortimur/api/rekap/obat/kode_obat/OBT-A-001/year/2015`