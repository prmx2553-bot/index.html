# index.html
function startGame() {
    let answer = prompt("ทายซิ... เค้าชอบกินอะไรที่สุด?");
    if(answer == "หมูกระทะ") { // เปลี่ยนคำตอบเป็นของคุณ
        alert("เก่งมากกก! เอาไปเลย 100 จุ๊บ ❤️");
        window.location.href = "https://your-next-page.com"; // หรือจะเปลี่ยนข้อความในหน้าเว็บก็ได้
    } else {
        alert("ว้าาา ทายผิด! ลองใหม่นะ");
    }
}
