**有好大分別，兩者最核心嘅差異在於「計算單位（粒度）」唔同**：一個係以「整隻 Case（個案）」**為單位，另一個係以**「每一個檢查項目／出錯機會（Opportunity）」為單位。

喺同一個工作表現入面，用呢兩種方法計出嚟嘅百分比會相差好遠。以下係兩者嘅直接對比：

| 比較維度 | 整體個案錯誤率<br>

<br>*(Overall Case Error Rate)* | 基於「總檢查機會」的錯誤率<br>

<img width="909" height="571" alt="image" src="https://github.com/user-attachments/assets/4936d83f-ab0e-46d1-8824-987f7d4ab740" />


### 用你嘅 6 隻 Checked Cases 做個實例對比

假設你 Check 咗 **6 隻 Cases**，每隻 Case 入面有 **20 個需要核對嘅資料欄位**（即總共有 $6 \times 20 = 120$ 個出錯機會）：

* **Case 1：** 犯咗 2 次 Error 1 + 1 次 Error 2（共 3 次 Mistakes）
* **Case 2：** 犯咗 2 次 Error 1（共 2 次 Mistakes）
* **Case 3：** 犯咗 1 次 Error 4（共 1 次 Mistake）
* **Case 4、5、6：** 完全無錯（0 次 Mistake）

用同一組數據，兩種計法會得出兩個截然不同嘅結果：

<img width="741" height="325" alt="image" src="https://github.com/user-attachments/assets/cc0893a5-dd0d-490c-8fa4-433521ede643" />


---

### Performance Review 應該點揀？

* **如果你無統計「每隻 Case 有幾多個欄位／檢查點」：** 唯一客觀可行嘅就係用 **整體個案錯誤率（50%）**，因為你無「總機會數」做分母。
* **如果你計到「總欄位數」，而且想喺評核時爭取更好觀感：** 個案錯誤率通常會顯得偏高（只要每隻 Case 唔小心錯 1 個字，就會變 100% Error Rate）；此時補充埋 **總檢查機會錯誤率（5%）**，就可以向評核者證明你嘅失誤只係極少數細微出錯，而唔係成份工作錯漏百出。
