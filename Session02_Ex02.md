Bạn là một chuyên gia Java Backend và bảo mật hệ thống. Hãy viết cho tôi class VNPayPaymentService bằng Java để thực hiện thanh toán trực tuyến. Tuyệt đối không hardcode API Key hay bất kỳ thông tin nhạy cảm nào. Yêu cầu kỹ thuật:
Hãy sử dụng biến môi trường (Environment Variable) thông qua hàm System.getenv() để nạp khóa bí mật.   
Viết thêm logic kiểm tra nếu biến môi trường bị thiếu (null hoặc rỗng) thì phải ném ra ngoại lệ phù hợp để đảm bảo an toàn hệ thống khi vận hành.  

Dưới đây là một ví dụ VNPayPaymentService theo hướng an toàn bảo mật, sử dụng System.getenv() để đọc cấu hình từ biến môi trường và ném ngoại lệ ngay khi thiếu cấu hình quan trọng.

package com.example.payment.service;

import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.net.URLEncoder;
import java.nio.charset.StandardCharsets;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

public class VNPayPaymentService {

    private final String vnpTmnCode;
    private final String vnpHashSecret;
    private final String vnpPayUrl;
    private final String vnpReturnUrl;

    public VNPayPaymentService() {
        this.vnpTmnCode = getRequiredEnv("VNPAY_TMN_CODE");
        this.vnpHashSecret = getRequiredEnv("VNPAY_HASH_SECRET");
        this.vnpPayUrl = getRequiredEnv("VNPAY_PAY_URL");
        this.vnpReturnUrl = getRequiredEnv("VNPAY_RETURN_URL");
    }

    /**
     * Đọc biến môi trường bắt buộc.
     * Nếu không tồn tại hoặc rỗng -> dừng hệ thống bằng Exception.
     */
    private String getRequiredEnv(String envName) {
        String value = System.getenv(envName);

        if (value == null || value.trim().isEmpty()) {
            throw new IllegalStateException(
                    "Missing required environment variable: " + envName
            );
        }

        return value.trim();
    }

    /**
     * Tạo URL thanh toán VNPay.
     *
     * @param amount Số tiền (VNĐ)
     * @param txnRef Mã giao dịch duy nhất
     * @param orderInfo Nội dung thanh toán
     * @return URL redirect sang VNPay
     */
    public String createPaymentUrl(
            long amount,
            String txnRef,
            String orderInfo
    ) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "Amount must be greater than 0"
            );
        }

        if (txnRef == null || txnRef.isBlank()) {
            throw new IllegalArgumentException(
                    "Transaction reference cannot be empty"
            );
        }

        Map<String, String> params = new TreeMap<>();

        params.put("vnp_Version", "2.1.0");
        params.put("vnp_Command", "pay");
        params.put("vnp_TmnCode", vnpTmnCode);

        // VNPay yêu cầu nhân 100
        params.put("vnp_Amount", String.valueOf(amount * 100));

        params.put("vnp_CurrCode", "VND");
        params.put("vnp_TxnRef", txnRef);
        params.put("vnp_OrderInfo", orderInfo);
        params.put("vnp_OrderType", "other");
        params.put("vnp_Locale", "vn");
        params.put("vnp_ReturnUrl", vnpReturnUrl);

        String queryString = buildQueryString(params);

        String secureHash = hmacSHA512(
                vnpHashSecret,
                queryString
        );

        return vnpPayUrl
                + "?"
                + queryString
                + "&vnp_SecureHash="
                + secureHash;
    }

    /**
     * Sinh query string theo chuẩn VNPay.
     */
    private String buildQueryString(Map<String, String> params) {

        return params.entrySet()
                .stream()
                .map(entry ->
                        urlEncode(entry.getKey())
                                + "="
                                + urlEncode(entry.getValue()))
                .collect(Collectors.joining("&"));
    }

    /**
     * HMAC SHA512 dùng để ký dữ liệu gửi VNPay.
     */
    private String hmacSHA512(
            String secretKey,
            String data
    ) {

        try {

            Mac mac = Mac.getInstance("HmacSHA512");

            SecretKeySpec secretKeySpec =
                    new SecretKeySpec(
                            secretKey.getBytes(StandardCharsets.UTF_8),
                            "HmacSHA512"
                    );

            mac.init(secretKeySpec);

            byte[] hashBytes =
                    mac.doFinal(data.getBytes(StandardCharsets.UTF_8));

            StringBuilder hash = new StringBuilder();

            for (byte b : hashBytes) {
                hash.append(String.format("%02x", b));
            }

            return hash.toString();

        } catch (Exception e) {
            throw new RuntimeException(
                    "Failed to generate VNPay signature",
                    e
            );
        }
    }

    private String urlEncode(String value) {
        return URLEncoder.encode(
                value,
                StandardCharsets.UTF_8
        );
    }
}
Thiết lập biến môi trường
Linux / macOS
export VNPAY_TMN_CODE=YOUR_TMN_CODE
export VNPAY_HASH_SECRET=YOUR_SECRET_KEY
export VNPAY_PAY_URL=https://sandbox.vnpayment.vn/paymentv2/vpcpay.html
export VNPAY_RETURN_URL=https://your-domain.com/payment/vnpay-return
Windows CMD
set VNPAY_TMN_CODE=YOUR_TMN_CODE
set VNPAY_HASH_SECRET=YOUR_SECRET_KEY
set VNPAY_PAY_URL=https://sandbox.vnpayment.vn/paymentv2/vpcpay.html
set VNPAY_RETURN_URL=https://your-domain.com/payment/vnpay-return
Ví dụ sử dụng
public class Main {

    public static void main(String[] args) {

        VNPayPaymentService paymentService =
                new VNPayPaymentService();

        String paymentUrl =
                paymentService.createPaymentUrl(
                        100000,
                        "ORDER_001",
                        "Thanh toan don hang ORDER_001"
                );

        System.out.println(paymentUrl);
    }
}
Điểm bảo mật đã áp dụng
Không hardcode TMN_CODE, HASH_SECRET.
Đọc cấu hình bằng System.getenv().
Kiểm tra null, rỗng (blank) trước khi khởi tạo service.
Ném IllegalStateException nếu thiếu biến môi trường để ứng dụng fail-fast ngay khi khởi động.
Kiểm tra đầu vào (amount, txnRef) để tránh dữ liệu không hợp lệ.
Không log hoặc trả về khóa bí mật.
Ký dữ liệu bằng HmacSHA512 đúng chuẩn VNPay.

Trong dự án thực tế sử dụng Spring Boot, bạn nên khởi tạo service này dưới dạng @Service và thực hiện kiểm tra biến môi trường trong constructor hoặc phương thức @PostConstruct để hệ thống phát hiện lỗi cấu hình ngay lúc startup.