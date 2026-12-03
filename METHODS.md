# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、27 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。函套、原封、自序、正文和卷尾按館方 IIIF 圖序定位。正文以漢字和正文大小的片假名書寫，與序文、欄側小字、藏印及透背分別記錄。

本機古籍 OCR 在 26 幅產出候選；第 27 幅空白封底直接據原圖確認。全冊逐幅核對本面墨跡、原來字形及欄序。逐幅評估正面墨書、個別欄側小字及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 27 canvases were inspected against the source images with AI assistance. Local historical OCR supplied candidates on 26 canvases. The blank back cover, frame 27, was checked directly. Visible ink, letterforms and column order were reviewed on all canvases.The edition follows the IIIF sequence from the case and covers through the preface, main text and closing leaves. It preserves vertical column order in the literary-Chinese preface and in the kanji-and-katakana main text. Side annotations and corrections are located independently. Seals and show-through are identified on the relevant faces. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00001755) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00001755/manifest.json)
