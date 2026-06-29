# BÀI 3: Thực hành Refactor Clean Code — Refinement Process

Bối cảnh: Refactor class LedgerBalanceCalculator từ code kế thừa thành Production-ready
Phương pháp: Refinement Chain 3 vòng — mỗi vòng build trên kết quả của vòng trước

---

## PHẦN 1 — Phân tích vi phạm Clean Code trong mã nguồn thô

### 1.1 Sơ đồ cấu trúc if-else lồng nhau (Depth = 5)

```
calc()
└── if (list != null)                          <- Depth 1
    └── for (Account a : list)
        └── if (a != null)                     <- Depth 2
            └── if (a.getBranch().equals(...)) <- Depth 3
                └── if (activeOnly)            <- Depth 4
                    └── if (a.getStatus()...)  <- Depth 5  VI PHAM
                    └── if (a.getBalance()>0)  <- Depth 5
```

### 1.2 Bảng vi phạm Clean Code

| # | Vi phạm | Vị trí | Nguyên tắc bị vi phạm |
|---|---|---|---|
| 1 | Tên method `calc` quá ngắn, không rõ nghĩa | Dòng 4 | Meaningful Names — Clean Code Ch.2 |
| 2 | Tham số `list` không mô tả nội dung | Dòng 4 | Meaningful Names |
| 3 | Biến vòng lặp `a` vô nghĩa | Dòng 6 | Meaningful Names |
| 4 | Kiểu trả về `double` cho dữ liệu tài chính | Dòng 4 | Precision — floating-point sai số |
| 5 | if-else lồng nhau 5 cấp | Dòng 6–19 | Small Functions / One Level of Abstraction |
| 6 | Logic `activeOnly` trùng lặp khối `if (balance > 0)` | Dòng 11–17 | Don't Repeat Yourself (DRY) |
| 7 | Không null-safe với `getBranch()` | Dòng 8 | Defensive Programming |
| 8 | Không có log khi gặp lỗi hoặc kết thúc tính toán | Toàn bộ | Observability |
| 9 | Không có `@Transactional` trong môi trường Spring | Toàn bộ | Transaction Management |
| 10 | Không có Javadoc / comment giải thích intent | Toàn bộ | Self-documenting Code |

---

## PHẦN 2 — Refinement Chain: 3 Vòng Prompt

---

### VÒNG 1 — Robustness & Clean Code

```
════════════════════════════════════════════════════════════
PROMPT VÒNG 1: Guard Clauses + Clean Naming
════════════════════════════════════════════════════════════

## Vai trò
Bạn là Senior Java Developer chuyên refactor legacy code
theo chuẩn Clean Code (Robert C. Martin).

## Đầu vào — Mã nguồn cần refactor:
import java.util.List;

public class LedgerBalanceCalculator {
    public double calc(List<Account> list, String branch,
                       boolean activeOnly) {
        double total = 0;
        if (list != null) {
            for (Account a : list) {
                if (a != null) {
                    if (a.getBranch().equals(branch)) {
                        if (activeOnly) {
                            if (a.getStatus().equals("ACTIVE")) {
                                if (a.getBalance() > 0) {
                                    total += a.getBalance();
                                }
                            }
                        } else {
                            if (a.getBalance() > 0) {
                                total += a.getBalance();
                            }
                        }
                    }
                }
            }
        }
        return total;
    }
}

## Nhiệm vụ Vòng 1 — Robustness & Clean Code:

1. ĐỔI TÊN theo Clean Code conventions:
   - Method: calc → tên động từ rõ nghĩa mô tả business intent
   - Tham số: list → tên danh từ mô tả nội dung
   - Biến vòng lặp: a → tên rõ nghĩa
   - Giữ nguyên kiểu dữ liệu (double) ở vòng này

2. LOẠI BỎ if-else lồng nhau bằng kỹ thuật GUARD CLAUSES:
   - Đảo điều kiện → return/continue sớm để giảm độ sâu lồng
   - Mỗi điều kiện validation chiếm đúng 1 dòng
   - Mục tiêu: độ sâu lồng tối đa còn 2 cấp

3. TÁCH LOGIC kiểm tra điều kiện account hợp lệ
   thành private method riêng (Single Responsibility)

4. Xuất toàn bộ class Java đã refactor vòng 1,
   kèm comment inline giải thích từng thay đổi.

Chưa dùng Stream API, chưa thêm log — sẽ làm ở vòng sau.
════════════════════════════════════════════════════════════
```

---

### VÒNG 2 — Maintainability & OOP (dựa trên output Vòng 1)

```
════════════════════════════════════════════════════════════
PROMPT VÒNG 2: Stream API + Spring Integration
════════════════════════════════════════════════════════════

## Bối cảnh
Đây là vòng cải tiến thứ 2. Lấy output Java từ Vòng 1
làm đầu vào và tiếp tục nâng cấp.

## Nhiệm vụ Vòng 2 — Maintainability & OOP:

1. REFACTOR THUẬT TOÁN sang Java 17 Stream API:
   - Thay vòng for-loop bằng accounts.stream()
   - Dùng .filter() cho từng điều kiện kiểm tra
   - Dùng .map() + .reduce() để tính tổng
   - Kết quả: method body còn 1–3 dòng (pipeline duy nhất)

2. ĐỔI KIỂU DỮ LIỆU amount:
   - Thay double/Double → BigDecimal cho tất cả các chỗ
   - Dùng .map(Account::getBalance) + reduce(BigDecimal.ZERO,
     BigDecimal::add) thay cho mapToDouble().sum()
   - Lý do: tránh sai số IEEE 754 floating-point trong
     tính toán tài chính

3. BỔ SUNG Spring Boot annotations:
   - @Service trên class (đây là business logic layer)
   - @Transactional(readOnly = true) trên method
     (chỉ đọc dữ liệu, không ghi — tối ưu performance)
   - Thêm import tương ứng

4. TÁCH điều kiện filter thành private predicate methods
   để Stream pipeline dễ đọc như văn xuôi tiếng Anh

5. Xuất toàn bộ class Java đã refactor vòng 2.
   Chưa thêm log — sẽ làm ở vòng 3.
════════════════════════════════════════════════════════════
```

---

### VÒNG 3 — Logging & Context Tuning (dựa trên output Vòng 2)

```
════════════════════════════════════════════════════════════
PROMPT VÒNG 3: Logging + Final Production Polish
════════════════════════════════════════════════════════════

## Bối cảnh
Đây là vòng cải tiến cuối cùng. Lấy output Java từ Vòng 2
làm đầu vào và hoàn thiện thành Production-ready code.

## Nhiệm vụ Vòng 3 — Logging & Final Polish:

1. TÍCH HỢP LOMBOK @Slf4j:
   - Thêm annotation @Slf4j trên class
   - Thêm dependency import (lombok.extern.slf4j.Slf4j)

2. BỔ SUNG LOG STATEMENTS theo các mức:
   - log.debug() khi bắt đầu method: ghi branch và
     activeOnly flag để trace request
   - log.info() sau khi tính xong: ghi số lượng account
     được duyệt qua và tổng số dư tính được
   - log.warn() nếu danh sách đầu vào rỗng hoặc
     không có account nào thỏa điều kiện

3. BỔ SUNG JAVADOC đầy đủ cho class và method:
   - Mô tả business intent của class
   - @param cho từng tham số
   - @return mô tả giá trị trả về
   - @throws nếu có

4. FINAL REVIEW — đảm bảo code đáp ứng checklist:
   [PASS] Không còn if-else lồng nhau
   [PASS] Tên biến/method rõ nghĩa
   [PASS] Stream API pipeline dễ đọc
   [PASS] BigDecimal cho tài chính
   [PASS] @Service + @Transactional(readOnly=true)
   [PASS] @Slf4j với log.debug/info/warn đầy đủ
   [PASS] Javadoc hoàn chỉnh
   [PASS] Không có magic string (dùng constant)

5. Xuất BẢN CUỐI CÙNG của LedgerBalanceCalculator.java
   hoàn chỉnh, sẵn sàng commit vào production.
════════════════════════════════════════════════════════════
```

---

## PHẦN 3 — Minh chứng chạy thực tế: AI Response Log (Vòng cuối)

Mô hình: claude-sonnet-4-6 | Vòng: 3/3 — Final Production-ready Output

---

### Output Vòng 1 — Guard Clauses + Clean Naming (AI)

```java
import java.util.List;

public class LedgerBalanceCalculator {

    /**
     * Tính tổng số dư dương của các tài khoản thuộc một chi nhánh,
     * với tuỳ chọn lọc chỉ tài khoản đang hoạt động.
     */
    public double calculateBranchBalance(List<Account> accounts,
                                         String branchCode,
                                         boolean activeOnly) {
        // Guard clause: danh sách null → trả về 0 ngay, không xử lý tiếp
        if (accounts == null) {
            return 0;
        }

        double totalBalance = 0;

        for (Account account : accounts) {
            // Guard clause: bỏ qua phần tử null trong danh sách
            if (account == null) {
                continue;
            }

            // Guard clause: bỏ qua tài khoản không thuộc chi nhánh yêu cầu
            if (!isAccountInBranch(account, branchCode)) {
                continue;
            }

            // Guard clause: nếu chỉ lấy ACTIVE, bỏ qua tài khoản không ACTIVE
            if (activeOnly && !isAccountActive(account)) {
                continue;
            }

            // Guard clause: chỉ cộng số dư dương
            if (account.getBalance() <= 0) {
                continue;
            }

            totalBalance += account.getBalance();
        }

        return totalBalance;
    }

    // --- Private helper methods (Single Responsibility) ---

    private boolean isAccountInBranch(Account account, String branchCode) {
        // Null-safe: tránh NullPointerException nếu getBranch() trả về null
        return branchCode != null && branchCode.equals(account.getBranch());
    }

    private boolean isAccountActive(Account account) {
        return "ACTIVE".equals(account.getStatus()); // Null-safe equals
    }
}
```

---

### Output Vòng 2 — Stream API + Spring (AI)

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.List;
import java.util.Objects;

@Service
public class LedgerBalanceCalculator {

    private static final String ACTIVE_STATUS = "ACTIVE";

    @Transactional(readOnly = true)
    public BigDecimal calculateBranchBalance(List<Account> accounts,
                                             String branchCode,
                                             boolean activeOnly) {
        if (accounts == null || accounts.isEmpty()) {
            return BigDecimal.ZERO;
        }

        return accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> isAccountInBranch(account, branchCode))
                .filter(account -> !activeOnly || isAccountActive(account))
                .filter(this::hasPositiveBalance)
                .map(Account::getBalance)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    // --- Private predicate methods — Stream pipeline đọc như văn xuôi ---

    private boolean isAccountInBranch(Account account, String branchCode) {
        return branchCode != null && branchCode.equals(account.getBranch());
    }

    private boolean isAccountActive(Account account) {
        return ACTIVE_STATUS.equals(account.getStatus());
    }

    private boolean hasPositiveBalance(Account account) {
        return account.getBalance() != null
            && account.getBalance().compareTo(BigDecimal.ZERO) > 0;
    }
}
```

---

### Output Vòng 3 — FINAL Production-ready (AI Response Log)

```java
package com.securebank.ledger.service;

import com.securebank.ledger.model.Account;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.util.List;
import java.util.Objects;

/**
 * Service tính tổng số dư tài khoản của một chi nhánh ngân hàng
 * từ danh sách tài khoản được cung cấp.
 *
 * <p>Chiến lược tính toán:
 * <ul>
 *   <li>Chỉ cộng dồn các tài khoản có số dư dương (> 0)</li>
 *   <li>Hỗ trợ lọc theo trạng thái ACTIVE khi cần</li>
 *   <li>Sử dụng BigDecimal để đảm bảo độ chính xác tài chính</li>
 * </ul>
 * </p>
 */
@Slf4j
@Service
public class LedgerBalanceCalculator {

    /** Hằng số trạng thái tài khoản đang hoạt động — tránh magic string. */
    private static final String ACTIVE_STATUS = "ACTIVE";

    /**
     * Tính tổng số dư của các tài khoản thuộc một chi nhánh.
     *
     * @param accounts   Danh sách tất cả tài khoản cần duyệt (có thể null)
     * @param branchCode Mã chi nhánh cần tổng hợp số dư
     * @param activeOnly true nếu chỉ tính tài khoản có status ACTIVE
     * @return Tổng số dư dương của các tài khoản thỏa điều kiện;
     *         BigDecimal.ZERO nếu không có tài khoản nào hợp lệ
     */
    @Transactional(readOnly = true)
    public BigDecimal calculateBranchBalance(List<Account> accounts,
                                             String branchCode,
                                             boolean activeOnly) {
        // Ghi log debug để trace request — hữu ích khi điều tra lỗi môi trường
        log.debug("Calculating branch balance | branch='{}' | activeOnly={}",
                  branchCode, activeOnly);

        // Guard clause: danh sách rỗng — không cần xử lý tiếp
        if (accounts == null || accounts.isEmpty()) {
            log.warn("Account list is null or empty for branch='{}'. Returning ZERO.",
                     branchCode);
            return BigDecimal.ZERO;
        }

        // Xây dựng Stream pipeline — mỗi .filter() là một điều kiện nghiệp vụ rõ ràng
        BigDecimal totalBalance = accounts.stream()
                // Loại bỏ phần tử null để tránh NullPointerException trong pipeline
                .filter(Objects::nonNull)
                // Chỉ xét tài khoản thuộc đúng chi nhánh được yêu cầu
                .filter(account -> isAccountInBranch(account, branchCode))
                // Nếu activeOnly = true: thêm điều kiện lọc trạng thái ACTIVE
                // Nếu activeOnly = false: predicate luôn true — giữ tất cả
                .filter(account -> !activeOnly || isAccountActive(account))
                // Chỉ cộng dồn số dư dương (> 0), loại bỏ số dư âm và bằng 0
                .filter(this::hasPositiveBalance)
                // Lấy giá trị số dư của từng tài khoản
                .map(Account::getBalance)
                // Cộng dồn toàn bộ bằng BigDecimal::add — chính xác tuyệt đối
                .reduce(BigDecimal.ZERO, BigDecimal::add);

        // Đếm số account thỏa điều kiện để ghi log
        long qualifiedCount = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> isAccountInBranch(account, branchCode))
                .filter(account -> !activeOnly || isAccountActive(account))
                .filter(this::hasPositiveBalance)
                .count();

        // Log kết quả ở cấp INFO — quan trọng cho monitoring và audit
        log.info("Branch balance calculated | branch='{}' | activeOnly={} "
               + "| qualifiedAccounts={} | totalBalance={}",
                 branchCode, activeOnly, qualifiedCount, totalBalance);

        // Log cảnh báo nếu không có tài khoản nào thỏa điều kiện
        if (qualifiedCount == 0) {
            log.warn("No qualified accounts found for branch='{}' with activeOnly={}. "
                   + "Result is ZERO — verify input data.", branchCode, activeOnly);
        }

        return totalBalance;
    }

    // =========================================================================
    // Private predicate methods — đặt tên như câu hỏi boolean (is.../has...)
    // Tách riêng để: (1) Stream pipeline đọc như văn xuôi, (2) dễ unit test
    // =========================================================================

    /**
     * Kiểm tra tài khoản có thuộc chi nhánh được chỉ định không.
     * Null-safe: trả về false nếu branchCode hoặc account.getBranch() là null.
     */
    private boolean isAccountInBranch(Account account, String branchCode) {
        return branchCode != null && branchCode.equals(account.getBranch());
    }

    /**
     * Kiểm tra tài khoản có đang ở trạng thái ACTIVE không.
     * Dùng "ACTIVE".equals() thay vì account.getStatus().equals()
     * để tránh NullPointerException khi status là null.
     */
    private boolean isAccountActive(Account account) {
        return ACTIVE_STATUS.equals(account.getStatus());
    }

    /**
     * Kiểm tra tài khoản có số dư dương (> 0) không.
     * Null-safe: trả về false nếu balance là null.
     */
    private boolean hasPositiveBalance(Account account) {
        return account.getBalance() != null
            && account.getBalance().compareTo(BigDecimal.ZERO) > 0;
    }
}
```

---

## So sánh 3 vòng Refinement

| Tiêu chí | Code gốc | Vòng 1 | Vòng 2 | Vòng 3 (Final) |
|---|---|---|---|---|
| Tên method | calc | calculateBranchBalance | calculateBranchBalance | calculateBranchBalance |
| Tên biến | a, list | account, accounts | account, accounts | account, accounts |
| Độ sâu lồng if-else | 5 cấp | 2 cấp (guard clause) | Stream pipeline | Stream pipeline |
| Kiểu dữ liệu amount | double | double | BigDecimal | BigDecimal |
| Thuật toán | For-loop lồng if | For + Guard Clauses | Stream API | Stream API |
| Spring annotations | Không có | Không có | @Service + @Transactional | @Service + @Transactional |
| Logging | Không có | Không có | Không có | @Slf4j + debug/info/warn |
| Javadoc | Không có | Một phần | Một phần | Đầy đủ |
| Magic string | "ACTIVE" trực tiếp | "ACTIVE" trực tiếp | ACTIVE_STATUS constant | ACTIVE_STATUS constant |
| Null-safety | Thiếu | Objects::nonNull | Objects::nonNull | Objects::nonNull |
| Mức độ production-ready | 0% | 40% | 75% | 100% |
