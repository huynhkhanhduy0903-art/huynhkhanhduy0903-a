/* Dieu khien menu, nhac, phong to anh va nut len dau trang */
document.addEventListener("DOMContentLoaded", function () {
    const nutMenu = document.getElementById("menuToggle");
    const thanhMenu = document.getElementById("mainNav");
    const nutLenDau = document.getElementById("floatingTop");

    /* Menu tren dien thoai */
    if (nutMenu && thanhMenu) {
        nutMenu.addEventListener("click", function () {
            const dangMo = thanhMenu.classList.toggle("mo");
            nutMenu.setAttribute("aria-expanded", String(dangMo));
        });

        thanhMenu.querySelectorAll("a").forEach(function (lienKet) {
            lienKet.addEventListener("click", function () {
                thanhMenu.classList.remove("mo");
                nutMenu.setAttribute("aria-expanded", "false");
            });
        });
    }

    /* Trinh phat nhac */
    const audio = document.getElementById("memoryAudio");
    const chonBai = document.getElementById("musicSelect");
    const nutNhac = document.getElementById("musicToggle");
    const bieuTuongNhac = document.getElementById("musicToggleIcon");
    const chuNutNhac = document.getElementById("musicToggleText");
    const danhSachNhac = [
        { ten: "Nguoi gieo mam xanh", tep: "images/amthanh2.mp3" },
        { ten: "Co hen voi thanh xuan", tep: "images/amthanh3.mp3" },
        { ten: "Vung ki uc", tep: "images/amthanh4.mp3" }
    ];
    let baiDangPhat = 0;
    let boHenGio = null;

    function capNhatNut(dangPhat) {
        if (bieuTuongNhac) bieuTuongNhac.textContent = dangPhat ? "Ⅱ" : "▶";
        if (chuNutNhac) chuNutNhac.textContent = dangPhat ? "ĐANG PHÁT" : "NGHE NHẠC";
        if (nutNhac) {
            nutNhac.setAttribute("aria-label", dangPhat ? "Tạm dừng nhạc" : "Phát nhạc");
            nutNhac.setAttribute("aria-pressed", String(dangPhat));
            nutNhac.classList.toggle("dangphat", dangPhat);
        }
    }

    function chinhAmLuong(mucDich, thoiGian) {
        if (!audio) return;
        clearInterval(boHenGio);
        const amLuongDau = audio.volume;
        const soBuoc = 20;
        let buoc = 0;

        boHenGio = setInterval(function () {
            buoc++;
            audio.volume = amLuongDau + (mucDich - amLuongDau) * buoc / soBuoc;
            if (buoc >= soBuoc) {
                clearInterval(boHenGio);
                audio.volume = mucDich;
            }
        }, thoiGian / soBuoc);
    }

    function batDauPhat(chiSo) {
        if (!audio || !danhSachNhac[chiSo]) return;
        baiDangPhat = chiSo;
        clearInterval(boHenGio);
        audio.pause();
        audio.src = danhSachNhac[chiSo].tep;
        audio.load();
        audio.volume = 0;

        audio.play().then(function () {
            capNhatNut(true);
            chinhAmLuong(0.72, 850);
        }).catch(function () {
            capNhatNut(false);
            alert("Không phát được nhạc. Hãy kiểm tra đường dẫn và định dạng file.");
        });
    }

    function phatBai(chiSo) {
        if (!audio || !danhSachNhac[chiSo]) return;
        if (audio.src && !audio.paused) {
            chinhAmLuong(0, 300);
            setTimeout(function () {
                batDauPhat(chiSo);
            }, 320);
        } else {
            batDauPhat(chiSo);
        }
    }

    if (nutNhac && audio) {
        nutNhac.addEventListener("click", function () {
            if (audio.paused) {
                phatBai(baiDangPhat);
            } else {
                chinhAmLuong(0, 300);
                setTimeout(function () {
                    audio.pause();
                    capNhatNut(false);
                }, 320);
            }
        });
    }

    if (chonBai) {
        chonBai.addEventListener("change", function () {
            phatBai(Number(chonBai.value));
        });
    }

    if (audio) {
        audio.addEventListener("ended", function () {
            baiDangPhat = (baiDangPhat + 1) % danhSachNhac.length;
            if (chonBai) chonBai.value = String(baiDangPhat);
            phatBai(baiDangPhat);
        });
        audio.addEventListener("error", function () {
            capNhatNut(false);
        });
    }

    /* Phong to anh trong album */
    const hopAnh = document.getElementById("photoLightbox");
    const anhPhongTo = document.getElementById("photoLightboxImg");
    const chuThichAnh = document.getElementById("photoLightboxCaption");
    const nutDongAnh = document.getElementById("closePhotoLightbox");

    if (hopAnh && anhPhongTo && chuThichAnh) {
        function dongHopAnh() {
            hopAnh.classList.remove("dangmo");
            anhPhongTo.src = "";
        }

        document.querySelectorAll(".theanh img").forEach(function (anh) {
            anh.addEventListener("click", function () {
                const theAnh = anh.closest(".theanh");
                const chuThich = theAnh ? theAnh.querySelector("figcaption") : null;
                const noiDung = chuThich ? chuThich.textContent.trim() : (anh.alt || "");
                anhPhongTo.src = anh.currentSrc || anh.src;
                anhPhongTo.alt = anh.alt || noiDung;
                chuThichAnh.textContent = noiDung;
                hopAnh.classList.add("dangmo");
            });
        });

        if (nutDongAnh) nutDongAnh.addEventListener("click", dongHopAnh);
        hopAnh.addEventListener("click", function (suKien) {
            if (suKien.target === hopAnh) dongHopAnh();
        });
        document.addEventListener("keydown", function (suKien) {
            if (suKien.key === "Escape" && hopAnh.classList.contains("dangmo")) {
                dongHopAnh();
            }
        });
    }

    /* Nut tro ve dau trang */
    if (nutLenDau) {
        window.addEventListener("scroll", function () {
            nutLenDau.classList.toggle("hiennut", window.scrollY > 400);
        });
        nutLenDau.addEventListener("click", function () {
            window.scrollTo({ top: 0, behavior: "smooth" });
        });
    }
});
