echo "# Tipsphodo-Lamdep" >> Tipsphodo-Lamdep.md
git init
git add Tipsphodo-Lamdep.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/phamthu22112011-ui/Tipsphodo-Lamdep.git
git push -u origin main
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Convert Link Shopee → Affiliate FB</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f6f9;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .container {
      background: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
      width: 420px;
    }
    input, button, textarea {
      width: 100%;
      padding: 10px;
      margin-top: 10px;
      border-radius: 6px;
      border: 1px solid #ccc;
    }
    button {
      background: #ee4d2d;
      color: white;
      border: none;
      cursor: pointer;
      font-weight: bold;
    }
    button:hover { background: #d84326; }
  </style>
</head>
<body>
  <div class="container">
    <h2 style="background:black;color:white;padding:10px;border-radius:6px;text-align:center;">Tipsphoido-Lamdep</h2>
    <p style="text-align:center;color:#666;margin-top:5px;">Dán link Shopee để nhận link URL có voucher</p>

    <input type="text" id="productLink" placeholder="Dán link sản phẩm Shopee vào đây...">

    <button onclick="convertLink()">Chuyển đổi</button>

    <textarea id="result" rows="4" placeholder="Link URL sẽ hiện ở đây..."></textarea>

    <button onclick="copyLink()" style="background:#1877f2;">📋 Copy Link</button>
  </div>

  <script>
    const AFFILIATE_ID = "17336860449";

    function convertLink() {
      let link = document.getElementById('productLink').value.trim();

      if (!link) {
        alert('Nhập link sản phẩm!');
        return;
      }

      if (!link.startsWith('http')) {
        alert('Link không hợp lệ!');
        return;
      }

      let voucher = "METAPAR1APRD22500";
      let originWithVoucher = link + (link.includes('?') ? '&' : '?') + "voucherCode=" + voucher;

      // Tạo URL hoàn chỉnh
      let params = new URLSearchParams({
        utm_medium: "affiliates",
        affiliate_id: AFFILIATE_ID,
        sub_id: "fb_ads",
        origin_link: originWithVoucher,
        utm_source: "facebook"
      });

      let newLink = "https://s.shopee.vn/an_redir?" + params.toString();

      document.getElementById('result').value = newLink;
    }

    function copyLink() {
      let text = document.getElementById('result').value;

      if (!text) {
        alert('Chưa có link để copy!');
        return;
      }

      navigator.clipboard.writeText(text)
        .then(() => {
          alert('Đã copy link!');
        })
        .catch(() => {
          alert('Không copy được, hãy copy thủ công!');
        });
    }
  </script>
</body>
</html>

