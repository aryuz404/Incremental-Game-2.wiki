# Technical Design Document<br/>Incremental Game
<br/>

## Content Version History
* 12-9-2021 <br/>
Version : v1.0 <br/>
Author : Aurelius Dilectio <br/>
Changes : Initial Document
* 3-10-2021 <br/>
Version : v1.1 <br/>
Author : Aurelius Dilectio <br/>
Changes : Penambahan fitur penyimpanan user progress secara local dan cloud

## Table of Content
### [Content Version](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#content-version-history) <br/>
### [1. Introduction](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#1-introduction) <br/>
[1.1 Purpose & Objective](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#11-purpose--objective) <br/>
[1.2 Project Scope](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#12-project-scope) <br/>
### [2. Technical Overview](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#2-technical-overview) <br/>
[2.1 Target System Requirements](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#21-target-system-requirements) <br/>
[2.2 Tools Used](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#22-tools-used) <br/>
[2.3 Engine & Middleware](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#23-engines--middleware) <br/>
[2.4 File Format](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#24-file-format) <br/>
[2.5 Technical Code](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#25-technical-code) <br/>
### [3. Technical Feature](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#3-technical-feature) <br/>
[3.1 Sistem Auto Collect Resource](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#31-sistem-auto-collect-resource) <br/>
[3.2 Fitur Tap-tap untuk collect Resource dan angka output yang dihasilkan](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#32-fitur-tap-tap-untuk-collect-resource-dan-angka-output-yang-ditampilkan) <br/>
[3.3 Fitur Unlock dan Upgrade Resource](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#33-fitur-unlock-dan-upgrade-resource) <br/>
[3.4 Achievement untuk Unlock Resource dan Jumlah Gold](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#34-achievement-untuk-unlock-resource-dan-jumlah-gold) <br/>
[3.5 Fitur Save/Load User Progress secara local dan cloud](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#35-fitur-saveload-user-progress-secara-local-dan-cloud) <br/>
### [4. Technical Design](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#4-technical-design) <br/>
[4.1 Class Diagram](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#41-class-diagram) <br/>
[4.2 Activity Diagram](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#42-activity-diagram) <br/>
### [5. Administrative Data](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#5-administrative-data) <br/>
[5.1 Server](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#51-server) <br/>
[5.2 Database](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#52-database) <br/>
### [6. Reusable Codes](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#6-reusable-codes) <br/>
[6.1 Restart Module](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#61-restart-module) <br/>
[6.2 Progress Data Module](https://github.com/aryuz404/Incremental-Game-2/wiki/Technical-Design-Document-(TDD)#62-progress-data-module)


## 1. Introduction
Incremental Game merupakan sebuah casual game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk mempercepat progress. Game ini menggunakan elemen tap-tap yang menghasilkan gold untuk memperkaya player. Game ini menggunakan ilmu matematika untuk menghasilkan gold per second dan terus bertambah setiap melakukan upgrade resource.

### 1.1 Purpose & Objective
Incremental Game ditargetkan pada pemain game casual yang suka memainkan game yang simpel untuk mengisi waktu luangnya. <br/>
Target utama game ini adalah untuk mengunlock semua resource yang dibutuhkan untuk meningkatkan progress. Pemain akan melakukan tap-tap pada koin untuk mempercepat penghasilan koin yang bisa digunakan untuk mengunlock dan mengupgrade resource yang ada.

### 1.2 Project Scope
Pada game ini akan diimplementasikan fitur berikut
* Sistem Auto Collect Resource
* Fitur tap-tap untuk collect resource dan angka output yang ditampilkan 
* Fitur Unlock dan Upgrade Resource
* Achievement untuk Unlock Resource dan jumlah Gold
* Fitur Save/Load User progress secara local dan cloud

## 2. Technical Overview
### 2.1 Target System Requirements
**Platform/OS** : Android 4.1 Jelly Bean API Level 16 <br/>
**RAM** : 512 MB

### 2.2 Tools Used
* Java SDK : jdk_1.8.0
* Unity : Ver 2018.3.3f1

### 2.3 Engines & Middleware
Game ini menggunakan Unity2D dan platform Firebase untuk mobile application

### 2.4 File Format
* Audio : .mp3 & .wav
* Scripts : .cs
* Sprites : .png

### 2.5 Technical Code
* Platform : Android Mobile
* Programming Language : C#

## 3. Technical Feature
### 3.1 Sistem Auto Collect Resource
3.1.1 Implementation 1 <br/>
Membuat script Game Manager untuk mengatur game flow dan Resource Controller untuk mengatur prefab Resource UI. Tambahkan script Resource Controller ke prefab Resource UI dan masukkan setiap variabelnya. Membuat game object Unlock Cost dan didisable. Membuat game object Game Manager dan dimasukkan script Game Manager. Membuat game object Gold Info dan Auto Collect Info sebagai child dari Canvas. Masukkan game object Gold Info dan Auto Collect Info kedalam Game Manager <br/>

### 3.2 Fitur tap-tap untuk collect resource dan angka output yang ditampilkan
3.2.1 Implementation 1 <br/>
Membuat game object dan script TapText lalu masukkan script kedalam game object dan dijadikan prefab. Edit script Game Manager dan tambahkan prefab TapText ke variabel di Game Manager. Membuat game object dan script TapArea lalu masukkan script ke dalam game object. Buat game object sprite Coin dan masukkan ke variabel di Game Manager. <br/>

### 3.3 Fitur Unlock dan Upgrade Resource
3.3.1 Implementasi 1 <br/> 
Menambah kode di script Resource Controller untuk menambahkan button dan listener. Buka prefab Resource UI dan tambahkan button dan Resource Image. Tambahkan kode di script Game Manager dan masukkan sprite ke dalam array Resource Sprite yang baru saja dibuat. <br/>
Menambah kode di script Resource Controller untuk menambah sistem Unlock ketika Resource UI diklik saat resource belum terbuka. Tambahkan kode pada Game Manager untuk mengatur hanya satu per satu resource yang dapat diunlock <br/>

### 3.4 Achievement untuk Unlock Resource dan jumlah Gold
3.4.1 Implementasi 1 <br/>
Membuat game object Image Achievement Pop Up dan buat game object text Header dan Title sebagai child dari Achievement Top Up. Membuat script Achievement Controller dan tambahkan script ke game object Achievement Pop Up. Tambahkan kode di script Resource Controller untuk memanggil pengecekan achievement

### 3.5 Fitur Save/Load User progress secara local dan cloud
3.5.1 Implementasi 1 <br/>
Kita membuat scene Loading dan membuat script UserProgressData, UserDataManager, dan LoadingController. Buat empty game object Loading dan masukkan script LoadingController. Buka script GameManager dan ResourceController dan ganti variabel TotalGold dengan Gold dari UserDataManager. Pada ResourceController tambahkan index dan ubah variabel level dan update fungsi SetConfig pada Game Manager. Setup Firebase SDK dan buat script AnalyticsManager dan tambahkan di script ResourceController untuk memanggil fungsi AnalyticsManager

## 4. Technical Design
### 4.1 Class Diagram
![Class Diagram](https://cdn.discordapp.com/attachments/800975839214043206/895001124019511356/unknown.png)

### 4.2 Activity Diagram
![Activity Diagram](https://cdn.discordapp.com/attachments/800975839214043206/895008402957279292/unknown.png)

## 5. Administrative Data
### 5.1 Server
Host IP : 192.168.1.13 <br/>
Domain Name : console.firebase.google <br/>
Username : Aurelius Dilectio <br/>
Password : ******* 

### 5.2 Database
Host IP : 192.168.1.13 <br/>
Domain Name : console.firebase.google <br/>
Server Username : Aurelius Dilectio <br/>
Server Password : ******** <br/>
DB Username : Aurelius Dilectio <br/>
DB Password : ********

## 6. Reusable Codes
### 6.1 Restart Module
6.1.1 Description <br/>
Modul ini digunakan untuk merestart game dengan menload ulang scene gameplay. Modul ini terdiri dari script RestartMomen.cs <br/>

6.1.2 How to use <br/>
Tambahkan script RestartMomen.cs pada button untuk me-restart game

### 6.2 Progress Data Module
6.2.1 Description <br/>
Modul ini digunakan untuk mendaftar variabel apa saja yang perlu disimpan progressnya. Modul ini terdiri dari script UserProgressData.cs dan UserDataManager.cs <br/>

6.2.2 How to use <br/>
Tambahkan script UserProgressData.cs untuk mendata variabel apa saja yang perlu disimpan. Kemudian tambahkan UserDataManager.cs untuk mengatur loading user progress data dari local maupun cloud dengan bantuan firebase <br/>

