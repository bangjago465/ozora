<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Profil muhammad zaki al-madyan</title>

<link rel="stylesheet"
href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#f5f5f5;
}

/* Banner */
.banner{
    height:500px;
    background:url('https://tse4.mm.bing.net/th/id/OIP.c--HVyfPW9DW98d7Vc1rvQHaEK?cb=thfvnextfalcon2&rs=1&pid=ImgDetMain&o=7&rm=3banner.jpg') center/cover no-repeat;
    position:relative;
    text-align:center;
    color:white;
}

.overlay{
    position:absolute;
    inset:0;
    background:rgba(0,0,0,0.3);
}

.banner-content{
    position:relative;
    z-index:2;
    padding-top:70px;
}

.banner h1{
    font-size:120px;
    font-weight:bold;
    letter-spacing:8px;
}

.profile-pic{
    width:140px;
    height:140px;
    border-radius:50%;
    border:5px solid white;
    margin:10px auto;
    background:url('https://thfvnext.bing.com/th/id/OIP.-Qy-rzU4DCJ11jUk6FdCEAHaLH?&rs=1&pid=ImgDetMain&o=7&rm=3profil.jpg') center/cover;
}

.banner h2{
    font-size:40px;
    margin-top:10px;
}

.banner p{
    font-size:24px;
}

/* Content */
.container{
    display:flex;
    min-height:500px;
}

/* Sidebar */
.sidebar{
    width:30%;
    background:#3d3b3b;
    padding:30px;
}

.sidebar ul{
    list-style:none;
}

.sidebar li{
    padding:20px 0;
    font-size:20px;
    font-weight:bold;
}

.sidebar i{
    margin-right:15px;
}

/* Main */
.content{
    width:70%;
    background:#434447;
    color:white;
    padding:30px 40px;
}

.section{
    margin-bottom:25px;
    border-bottom:1px solid rgba(255,255,255,0.3);
    padding-bottom:15px;
}

.section h3{
    margin-bottom:10px;
    text-transform:uppercase;
}

/* Footer */
.footer{
    background:#4fc7d0;
    color:white;
    text-align:center;
    padding:25px;
    font-size:24px;
    font-style:italic;
    font-weight:bold;
}
</style>
</head>
<body>

<!-- Banner -->
<section class="banner">
    <div class="overlay"></div>

    <div class="banner-content">
        <h1>ZAKI</h1>

        <div class="profile-pic"></div>

        <h2>Muhamad zaki al-madyan</h2>
        <p>Kelas H | Prodi Sistem Informasi</p>
    </div>
</section>

<!-- Content -->
<div class="container">

    <div class="sidebar">
        <ul>
            <li><i class="fa-solid fa-user"></i> Profil</li>
            <li><i class="fa-solid fa-graduation-cap"></i> Riwayat Pendidikan</li>
            <li><i class="fa-solid fa-users"></i> Riwayat Organisasi</li>
            <li><i class="fa-solid fa-briefcase"></i> Riwayat Pekerjaan</li>
            <li><i class="fa-solid fa-pen-to-square"></i> Karya Tulis / Produk</li>
        </ul>
    </div>

    <div class="content">

        <div class="section">
            <h3>Profil</h3>
            <p>
                Saya adalah mahasiswa Prodi Sistem Informasi yang memiliki
                minat di bidang teknologi dan ingin terus belajar serta berkembang.
            </p>
        </div>

        <div class="section">
            <h3>Riwayat Pendidikan</h3>
            <p>Lulusan SMAN 6 bungo.</p>
        </div>

        <div class="section">
            <h3>Riwayat Organisasi</h3>
            <p>Tidak ada.</p>
        </div>

        <div class="section">
            <h3>Riwayat Pekerjaan</h3>
            <p>tidak ada.</p>
        </div>

        <div class="section">
            <h3>Karya Tulis / Produk</h3>
            <p>Tidak ada.</p>
        </div>

    </div>
</div>

<!-- Footer -->
<div class="footer">
    "tidak semua bambu tumbuhnya lurus."
</div>

</body>
</html>
