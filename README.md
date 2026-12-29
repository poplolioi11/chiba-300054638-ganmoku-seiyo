# 《眼目精要》（文政元年，大坂，千葉大學附屬圖書館亥鼻分館，國書 300054638） / Ganmoku seiyō — Eye Diseases and Ophthalmology in Edo Japan (Osaka, 1818, Chiba 58318)

《眼目精要》是日本江戶時代的眼科書。本件為千葉大學附屬圖書館亥鼻分館藏本 58318，卷末書目頁題文政元年（1818）大坂伊丹屋善兵衛版。卷前目錄將眼病、藥名和原書丁次相連，正文兼用漢字與假名，書末另有漢文說明和書坊廣告。研究者可據以比對眼科詞彙的讀音、醫書的檢索方式和書坊的刊行活動。

一冊 73 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Ganmoku seiyō is an Edo-period Japanese book on eye diseases. The bookseller’s list at the end of copy 58318 at Chiba University Library names Itamiya Zenbei of Osaka and is dated Bunsei 1 (1818). The opening index links eye conditions and historical drug names to numbered leaves. Kana glosses, a closing passage in literary Chinese and a list of other publications offer evidence for the history of medical vocabulary, reading and bookselling in Japan.

All 73 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054638-ganmoku-seiyo/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054638) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054638/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054638-ganmoku-seiyo)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

要從病名或藥名找原文，先看 [目錄逐條索引](contents.tsv)。每列附欄號、轉錄和館藏影像連結。009L06、010R04、011L03 各帶下一欄連讀。目錄裡的「同」保留原樣，丁次與影像編號不可互換。004 及 007 右面有透字，未重錄。014 左面起有編校者題署及正文。072 左面可讀書坊目錄及刊記。

[目錄與正文對讀](selected-links.tsv)選取 24 組可互查的標題。此表是編者所加的定位工具，題名用字未必相同。006L06「眼目蒸藥」下題廿一丁，007L01「病目洗藥」下題廿八丁。兩題分見正文 040L07 和 041L01。兩者之間的 041 右面最後一欄為「眼目精要月」，緊接左面可見「卷一星」版口。只記目錄的跳號，未補頁、改號或推斷原件缺丁。

[Selected links](selected-links.tsv) connect 24 index entries to the relevant headings. Compare 006L06 and 007L01 with 040L07 and 041L01. The printed references jump from leaf 21 to 28. The source moves from the Moon section to the Star section here. The gap in numbering alone does not establish physical loss.

023 左眼圖上方一組、下方七組標籤由右往左，048 右面另有小圖，見 [圖區索引](marks.tsv)。欄框依縮圖估定位，普通九欄頁參照首尾欄中心分配。小字接在所附文字之後，左右雙訓通常先右後左，方向須對照原圖。用 022 的橡實、白丁香兩條可核看雙側小字。原刻句圈不等同現代斷句。

目録は画像003左から014右までです。丁付と画像番号は異なります。見開き023の眼図に付した文字は、図の上の一組、下の七組の順で収録しました。

The contents index groups consecutive columns belonging to one entry. It retains printed references without inferring a modern page number. The text starts on the left half of frame 014. For gloss placement see 022. Follow the eight labels around the eye in 023 and compare the smaller drawing in 048. The left half of 072 contains a bookseller’s list.

To locate a column, join the two region tables on frame, side and observed_index. Marginal regions do not add to the column count. The PDF links each page to the source image and the continuous text places one column on each line.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 5060 段欄內成對的〔 〕，包括小標題、夾注及小字。小字與旁注保留原錄。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Glosses and side notes retain their original readings. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 606 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 538 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054638-ganmoku-seiyo/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。依影像、左右半葉與直欄定位。保留可辨漢字、假名、旁訓、項首圓圈及原書丁次。反面透字不重錄，印記和紙張缺損另記。原書丁次與數位影像序號分列。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. Locations refer to images, sides and vertical columns. Legible kanji, kana, glosses, circular entry marks and original leaf references are preserved. Show-through is excluded from the running text. Seals and damage are described separately. Printed leaf numbers are distinguished from digital image numbers.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館，DIG-CBUL-10238，函號 58318。千葉館目列「藤井 呂求子 見隆」，國書影像清單作者欄作「政武 他」，兩者並存，不推定為同一人。範圍限本件 73 幅，未合併同名其他冊。僅供歷史研究。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10238, shelf number 58318. The Chiba catalogue lists 藤井 呂求子 見隆, while the manifest gives 政武 他. The two attributions are recorded separately. Coverage is limited to the 73 images in this object. Other copies or volumes have not been merged. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《眼目精要》（文政元年，大坂，千葉大學附屬圖書館亥鼻分館，國書 300054638） / Ganmoku seiyō — Eye Diseases and Ophthalmology in Edo Japan (Osaka, 1818, Chiba 58318)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054638-ganmoku-seiyo/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054638-ganmoku-seiyo/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
