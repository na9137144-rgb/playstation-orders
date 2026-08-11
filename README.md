# playstation-orders<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>طلبات البلايستيشن</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: Tahoma, Arial, sans-serif;
            background: #0b1020;
            color: white;
        }

        .container {
            width: 100%;
            max-width: 700px;
            margin: auto;
            padding: 15px;
        }

        .header {
            background: linear-gradient(135deg, #17213b, #263b6b);
            border-radius: 20px;
            padding: 25px 18px;
            margin-bottom: 15px;
            text-align: center;
        }

        .header h1 {
            margin: 0 0 8px;
            font-size: 28px;
        }

        .header p {
            margin: 0;
            color: #cbd5e1;
            font-size: 14px;
        }

        .card {
            background: #121a2d;
            border: 1px solid #263553;
            border-radius: 18px;
            padding: 16px;
            margin-bottom: 15px;
        }

        .card h2 {
            margin-top: 0;
            font-size: 20px;
        }

        label {
            display: block;
            margin-bottom: 7px;
            color: #d5dbea;
        }

        input,
        select {
            width: 100%;
            padding: 13px;
            border-radius: 12px;
            border: 1px solid #354563;
            background: #0c1426;
            color: white;
            font-size: 16px;
            outline: none;
        }

        .product {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            background: #0c1426;
            border: 1px solid #273754;
            border-radius: 13px;
            padding: 10px;
            margin-bottom: 9px;
        }

        .product-info {
            flex: 1;
        }

        .product-name {
            font-size: 16px;
        }

        .price {
            display: block;
            margin-top: 4px;
            color: #9eafd0;
            font-size: 13px;
        }

        .quantity {
            width: 85px;
            padding: 10px 7px;
            text-align: center;
        }

        .total {
            text-align: center;
            font-size: 23px;
            font-weight: bold;
            background: #0c1426;
            padding: 15px;
            border-radius: 14px;
            margin-bottom: 12px;
        }

        .send-button {
            width: 100%;
            border: none;
            border-radius: 14px;
            padding: 16px;
            background: #20c76b;
            color: white;
            font-size: 18px;
            font-weight: bold;
            cursor: pointer;
        }

        .clear-button {
            width: 100%;
            border: none;
            border-radius: 14px;
            padding: 14px;
            background: #293754;
            color: white;
            font-size: 16px;
            margin-top: 9px;
            cursor: pointer;
        }

        .note {
            text-align: center;
            color: #93a4c7;
            font-size: 12px;
            margin-top: 12px;
            line-height: 1.7;
        }
    </style>
</head>

<body>

<div class="container">

    <div class="header">
        <h1>🎮 طلبات البلايستيشن</h1>
        <p>اختار رقم الجهاز والمنتجات ثم أرسل طلبك</p>
    </div>

    <!-- بيانات العميل -->
    <div class="card">

        <h2>📋 بيانات الطلب</h2>

        <label>رقم الجهاز</label>

        <select id="device">
            <option value="">اختر رقم الجهاز</option>
            <option value="الجهاز 1">الجهاز 1</option>
            <option value="الجهاز 2">الجهاز 2</option>
            <option value="الجهاز 3">الجهاز 3</option>
            <option value="الجهاز 4">الجهاز 4</option>
        </select>

        <br><br>

        <label>اسم العميل</label>

        <input
            type="text"
            id="customerName"
            placeholder="اكتب اسمك"
        >

    </div>

    <!-- المنتجات -->
    <div id="products"></div>

    <!-- إرسال الطلب -->
    <div class="card">

        <div class="total">
            الإجمالي:
            <span id="total">0</span>
            جنيه
        </div>

        <button class="send-button" onclick="sendOrder()">
            📲 إرسال الطلب على واتساب
        </button>

        <button class="clear-button" onclick="clearOrder()">
            مسح الطلب
        </button>

        <div class="note">
            عند الضغط على إرسال الطلب سيتم فتح واتساب على رقم المحل
            والطلب سيكون مكتوبًا وجاهزًا للإرسال.
        </div>

    </div>

</div>


<script>

    /*
        رقم واتساب المحل
        01503380278
        تمت كتابته بصيغة دولية لمصر:
        201503380278
    */

    const whatsappNumber = "201503380278";


    /*
        قائمة المنتجات
    */

    const sections = [

        {
            title: "🥤 المشروبات الباردة",

            items: [
                ["بيبسي", 25],
                ["بيبسي بلاستيك", 15],
                ["فيوري", 30],
                ["تويست", 25],
                ["فولت", 15],
                ["فولت", 20]
            ]
        },

        {
            title: "☕ المشروبات الساخنة",

            items: [
                ["شاي", 10],
                ["قهوة", 25],
                ["نسكافيه 3 في 1", 20],
                ["نسكافيه كوفي ميكس", 20],
                ["نسكافيه بلاك", 15]
            ]
        },

        {
            title: "💧 المياه",

            items: [
                ["مياه كبيرة", 12],
                ["مياه صغيرة", 10]
            ]
        },

        {
            title: "🍟 السناكس",

            items: [
                ["شيبسي", 10],
                ["بطاطس — كاتشب / مايونيز", 25]
            ]
        },

        {
            title: "🥪 الأكل",

            items: [
                ["ساندوتش جبنة بيضاء", 10],
                ["ساندوتش لانشون", 10],
                ["ساندوتش بيض", 10],
                ["ساندوتش شيكولاته", 10],
                ["ساندوتش تونة", 15]
            ]
        }

    ];


    /*
        إنشاء أقسام المنتجات
    */

    const productsContainer =
        document.getElementById("products");


    sections.forEach(function(section) {

        const sectionCard =
            document.createElement("div");

        sectionCard.className = "card";

        const title =
            document.createElement("h2");

        title.textContent = section.title;

        sectionCard.appendChild(title);


        section.items.forEach(function(item, index) {

            const product = document.createElement("div");

            product.className = "product";


            const info =
                document.createElement("div");

            info.className = "product-info";


            const name =
                document.createElement("div");

            name.className = "product-name";

            name.textContent = item[0];


            const price =
                document.createElement("span");

            price.className = "price";

            price.textContent =
                item[1] + " جنيه";


            info.appendChild(name);

            info.appendChild(price);


            /*
                قائمة اختيار العدد
                من 0 إلى 10
            */

            const quantity =
                document.createElement("select");

            quantity.className = "quantity";

            quantity.dataset.name = item[0];

            quantity.dataset.price = item[1];


            for (let i = 0; i <= 10; i++) {

                const option =
                    document.createElement("option");

                option.value = i;

                option.textContent = i;

                quantity.appendChild(option);
            }


            quantity.addEventListener(
                "change",
                calculateTotal
            );


            product.appendChild(info);

            product.appendChild(quantity);

            sectionCard.appendChild(product);

        });


        productsContainer.appendChild(sectionCard);

    });


    /*
        حساب الإجمالي
    */

    function calculateTotal() {

        let total = 0;


        const quantities =
            document.querySelectorAll(".quantity");


        quantities.forEach(function(select) {

            const quantity =
                Number(select.value);

            const price =
                Number(select.dataset.price);


            total += quantity * price;

        });


        document.getElementById("total")
            .textContent = total;

    }


    /*
        إرسال الطلب إلى واتساب
    */

    function sendOrder() {

        const device =
            document.getElementById("device").value;


        const customerName =
            document.getElementById("customerName")
                .value.trim();


        if (device === "") {

            alert("من فضلك اختر رقم الجهاز");

            return;
        }


        if (customerName === "") {

            alert("من فضلك اكتب اسم العميل");

            return;
        }


        const quantities =
            document.querySelectorAll(".quantity");


        let orderText =
            "🎮 طلب جديد من البلايستيشن\n\n";


        orderText +=
            "👤 اسم العميل: " +
            customerName +
            "\n";


        orderText +=
            "🎮 رقم الجهاز: " +
            device +
            "\n\n";


        orderText +=
            "🛒 الطلب:\n";


        let total = 0;

        let hasProducts = false;


        quantities.forEach(function(select) {

            const quantity =
                Number(select.value);


            if (quantity > 0) {

                hasProducts = true;


                const name =
                    select.dataset.name;


                const price =
                    Number(select.dataset.price);


                const itemTotal =
                    quantity * price;


                total += itemTotal;


                orderText +=
                    "• " +
                    name +
                    " × " +
                    quantity +
                    " = " +
                    itemTotal +
                    " جنيه\n";

            }

        });


        if (!hasProducts) {

            alert("من فضلك اختر منتجًا واحدًا على الأقل");

            return;
        }


        orderText +=
            "\n💰 الإجمالي: " +
            total +
            " جنيه";


        /*
            فتح واتساب على رقم المحل مباشرة
        */

        const whatsappURL =
            "https://wa.me/" +
            whatsappNumber +
            "?text=" +
            encodeURIComponent(orderText);


        window.location.href = whatsappURL;

    }


    /*
        مسح الطلب
    */

    function clearOrder() {

        document.getElementById("device").value = "";

        document.getElementById("customerName").value = "";


        document.querySelectorAll(".quantity")
            .forEach(function(select) {

                select.value = "0";

            });


        document.getElementById("total")
            .textContent = "0";

    }

</script>

</body>
</html>
