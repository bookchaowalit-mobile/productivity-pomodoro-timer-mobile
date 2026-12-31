# SPEC-001 บันทึกรายรับรายจ่าย (MoneyFlow)

เกณฑ์รับงานของสิ่งที่ใช้อยู่จริง เขียนย้อนหลัง 2026-12-31 จาก `PRODUCT.md` และการทดสอบที่มี ไม่ได้เพิ่มความต้องการใหม่

ชื่อ repo ไม่ตรงกับแอป ตามที่ `PRODUCT.md` บอกไว้ เกณฑ์นี้เป็นของแอปที่มีอยู่จริง

## เกณฑ์รับงาน (acceptance criteria)

| ข้อ | ต้องเป็นจริง | พิสูจน์ด้วย |
|---|---|---|
| AC-01 | ยอดคงเหลือเท่ากับรายรับลบรายจ่าย | `app/src/test/java/com/bookchaowalit/moneyflow/viewmodel/TotalsTest.kt`: "balanceIsIncomeMinusExpenses" |
| AC-02 | ไม่รับจำนวนศูนย์ ติดลบ หรือไม่ใช่ตัวเลข | `app/src/test/java/com/bookchaowalit/moneyflow/viewmodel/TotalsTest.kt`: "zeroNegativeAndNonFiniteAmountsAreRejected" |
| AC-03 | ลบรายการแล้วยอดเปลี่ยนตาม | `app/src/test/java/com/bookchaowalit/moneyflow/viewmodel/TotalsTest.kt`: "deletingATransactionUpdatesTotals" |
| AC-04 | ลบหนึ่งรายการแล้วรายการอื่นยังอยู่ | `app/src/test/java/com/bookchaowalit/moneyflow/viewmodel/TransactionIdTest.kt`: "deletingOneTransactionKeepsTheOthers" |
| AC-05 | สรุปหมวดนับเฉพาะรายจ่าย เรียงมากไปน้อย | `app/src/test/java/com/bookchaowalit/moneyflow/viewmodel/ExpensesByCategoryTest.kt`: "groupsExpensesSortsByTotalAndIgnoresIncome" |
| AC-06 | เพิ่มติดกันเร็ว ๆ แล้วไม่ได้รหัสซ้ำ | `app/src/test/java/com/bookchaowalit/moneyflow/viewmodel/TransactionIdTest.kt`: "transactionsAddedBackToBackGetDistinctIds" |

## นอกขอบเขต

การต่อบัญชีธนาคาร และการเปลี่ยนชื่อ repo
