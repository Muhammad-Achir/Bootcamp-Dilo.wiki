# Technical Design Document
#  [Incremental Game - Firebase]

 
Content version history

Time	Ver	Author	Changes/improvement
14-12-2021	0.0	Achir	Make Full Incremental Game
15-12-2021	0.1	Achir	Connect game to firebase
		 
Table of Content
Template Version history1
Content version history2
Table of Content3
1Introduction4
2Technical Overview4
2.1Target System Requirements4
2.2Tools Used4
2.3Engines & Middleware5
2.4File Format5
2.5Technical Code5
3Technical Feature5
3.1Feature A5
3.2Feature B6
4Technical Design6
4.1System Architecture6
4.2Class Diagram7
4.3Database Diagram8
5Administrative Data8
5.1Server8
5.2Database8
5.3Other8
6Reusable Codes8
6.1FB Module8
6.2Blablabla Module9
7Other Notes9
￼
 
## 1	Introduction
Incremental game merupakan sebuah game trivia di mana player diharuskan untuk mengklik area yang sudah disediakan untuk menambahkan koin pemain. Game ini mengimplementasikan ilmu matematika dimana pemain harus memiliki koin sebanyak-banyaknya untuk dapat meng-upgrade dan meng-unlock fitur penambahan koin secara otomatis.

### 1.1	Purpose & Objective
Incremental game ditargetkan untuk pemain trivia, terutama para orang yang benar-benar memiliki banyak waktu luang untuk memainkan game. Seperti para youtuber yang salah satu videonya berupa duduk dua jama tanpa melakukan apa-apa tapi videonya viral, atau para youtuber gaming yang memainkan game-game tanpa akhir.
Target utama dalam game ini adalah untuk mendapatkan score sebanyak-banyaknya. 


### 1.2	Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
-	Klik area tertentu pada layer untuk mendapatkan koin
-	Raih jumlah koin tertentu untuk membuka (unlock) resource baru.
-	Raih jumlah koin tertentu untuk dapat meningkatkan (upgrade) resource tertentu.


## 2	Technical Overview
### 2.1	Target System Requirements
Platform/OS: Android 4.1 API level 16
RAM: 512MB

### 2.2	Tools Used
Users	Tool	Use
Prog	Java SDK	Jdk_v1.8.0 and jre_v1.8.0
Prog	Unity	Ver 2019.4 Lts

### 2.3	Engines & Middleware
Game ini akan menggunakan Unity 2D game engine. Pengaturan koin dalam game pun menyerupai fitur kalkulator agar koin dapat berkurang dan bertambah sesuai perikulaku yang diberikan.

### 2.4	File Format
Assetes	.png	Image used in game
Code Script	.cs	Game Script
		

### 2.5	Technical Code
### 2.5.1	Technical specification
Type	Description
Platform:	Android Mobile
Programming language:	C#

 

## 3	Technical Feature
### 3.1	Increment and decrement coin
Pada permainan akan memfokuskan penjumlahan dan pengurangan terhadap koin tersebut. 

###3.1.1	Solution 1  - Implementation Script
Koin akan diatur melalui pemrograman dengan rumus tertentu yang digunakan

Penjumlahan melalui script digunakan untuk lebih meringankan game tersebut.

### 3.2	Unlock and Upgrade Resource
Pemain dapan membuka dan meningkatkan resourcenya.
### 3.2.1	Implementation – Script control flow
Menggunakan fitur control flow pada script untuk mengatur jika koin pemain sudah mencukupi untuk melakukan upgrade atau unlock.

Pengaturan melalui script digunakan karena dengan menggunakan script kita akan lebih mudah mengatur fitur unlock dan upgrade.

## 4	Technical Design
### 4.1	Class Diagram
![](https://drive.google.com/drive/folders/1zl5gfzbB1BqEfgSyrJgytGg5Sh3nk-S1?usp=sharing)
https://drive.google.com/drive/folders/1zl5gfzbB1BqEfgSyrJgytGg5Sh3nk-S1?usp=sharing 


### 4.2	Activity Diagram
![](https://drive.google.com/drive/folders/1zl5gfzbB1BqEfgSyrJgytGg5Sh3nk-S1?usp=sharing)
https://drive.google.com/drive/folders/1zl5gfzbB1BqEfgSyrJgytGg5Sh3nk-S1?usp=sharing

## 5	Administrative Data
### 5.1	Server
Item	Value	Note
Host IP		
Domain name		
Username		
Password		

### 5.2	Database
Item	Value	Note
Host IP		
Domain name		
Server username		
Sserver password		
DB username		
DB password		
5.3	Other
Item	Value	Note
Google store account		
Apple developer id		
Username		
Password		

6	Reusable Codes
Incremental game from project two.

7	Other Notes
Collect infinity coin.

