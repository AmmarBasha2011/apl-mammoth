Last updated: 2026-12-02

# مكتبة mammoth للغة APL

docx إلى HTML. كلمات عربية للغة APL تلف حزمة Python الحقيقية `mammoth`.

## التثبيت

```
عمار مكتبة تحميل mammoth
```

أو من داخل مشروعك:

```apl
استورد mammoth
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `mammoth`، فلازم تكون متسطبة:

```
pip install mammoth
```

## الكلمات اللي بتضيفها

**229 عنصراً عربياً** (الدوال: 222، الثوابت: 7).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ماموث_اقرأ_يمبيديد_ستيل_طبّق` | `mammoth.read_embedded_style_map` | دالة |
| `ماموث_ترانسفورمس_باراجراف` | `mammoth.transforms.paragraph` | دالة |
| `ماموث_ترانسفورمس_جلب_ديسيندانتس` | `mammoth.transforms.get_descendants` | دالة |
| `ماموث_ترانسفورمس_جلب_ديسيندانتس_من_نوع` | `mammoth.transforms.get_descendants_of_type` | دالة |
| `ماموث_ترانسفورمس_شغّل` | `mammoth.transforms.run` | دالة |
| `ماموث_ترانسفورمس_يليمينت_من_نوع` | `mammoth.transforms.element_of_type` | دالة |
| `ماموث_خيارات_اقرأ_خيارات` | `mammoth.options.read_options` | دالة |
| `ماموث_دوكس_اقرأ` | `mammoth.docx.read` | دالة |
| `ماموث_دوكس_بودي_كسمل_ريدير` | `mammoth.docx.body_xml.reader` | دالة |
| `ماموث_دوكس_دوكومينت_كسمل_اقرأ_دوكومينت_كسمل_يليمينت` | `mammoth.docx.document_xml.read_document_xml_element` | دالة |
| `ماموث_دوكس_ريلاتيونشيبس_كسمل_اقرأ_ريلاتيونشيبس_كسمل_يليمينت` | `mammoth.docx.relationships_xml.read_relationships_xml_element` | دالة |
| `ماموث_دوكس_ريلاتيونشيبس_كسمل_ريلاتيونشيب` | `mammoth.docx.relationships_xml.Relationship` | دالة |
| `ماموث_دوكس_ريلاتيونشيبس_كسمل_ريلاتيونشيبس` | `mammoth.docx.relationships_xml.Relationships` | دالة |
| `ماموث_دوكس_ريلاتيونشيبس_كسمل_ريلاتيونشيبس_جد_تارجيت_حسب_ريلاتيونشيب_يد` | `mammoth.docx.relationships_xml.Relationships.find_target_by_relationship_id` | دالة |
| `ماموث_دوكس_ريلاتيونشيبس_كسمل_ريلاتيونشيبس_جد_تارجيتس_حسب_نوع` | `mammoth.docx.relationships_xml.Relationships.find_targets_by_type` | دالة |
| `ماموث_دوكس_ستيل_طبّق_اقرأ_ستيل_طبّق` | `mammoth.docx.style_map.read_style_map` | دالة |
| `ماموث_دوكس_ستيل_طبّق_اكتب_ستيل_طبّق` | `mammoth.docx.style_map.write_style_map` | دالة |
| `ماموث_دوكس_ستيليس_كسمل_اقرأ_ستيليس_كسمل_يليمينت` | `mammoth.docx.styles_xml.read_styles_xml_element` | دالة |
| `ماموث_دوكس_ستيليس_كسمل_ستيل` | `mammoth.docx.styles_xml.Style` | دالة |
| `ماموث_دوكس_ستيليس_كسمل_ستيليس` | `mammoth.docx.styles_xml.Styles` | دالة |
| `ماموث_دوكس_ستيليس_كسمل_ستيليس_إنشاء` | `mammoth.docx.styles_xml.Styles.create` | دالة |
| `ماموث_دوكس_ستيليس_كسمل_ستيليس_جد_باراجراف_ستيل_حسب_يد` | `mammoth.docx.styles_xml.Styles.find_paragraph_style_by_id` | دالة |
| `ماموث_دوكس_ستيليس_كسمل_ستيليس_جد_تابل_ستيل_حسب_يد` | `mammoth.docx.styles_xml.Styles.find_table_style_by_id` | دالة |
| `ماموث_دوكس_ستيليس_كسمل_ستيليس_جد_تشاراكتير_ستيل_حسب_يد` | `mammoth.docx.styles_xml.Styles.find_character_style_by_id` | دالة |
| `ماموث_دوكس_ستيليس_كسمل_ستيليس_جد_نومبيرينج_ستيل_حسب_يد` | `mammoth.docx.styles_xml.Styles.find_numbering_style_by_id` | دالة |
| `ماموث_دوكس_ستيليس_كسمل_نومبيرينج_ستيل` | `mammoth.docx.styles_xml.NumberingStyle` | دالة |
| `ماموث_دوكس_فيليس_فيليس` | `mammoth.docx.files.Files` | دالة |
| `ماموث_دوكس_فيليس_فيليس_افتح` | `mammoth.docx.files.Files.open` | دالة |
| `ماموث_دوكس_فيليس_يكستيرنال_ملف_اكسيس_يس_ديسابليد_خطأ` | `mammoth.docx.files.ExternalFileAccessIsDisabledError` | دالة |
| `ماموث_دوكس_فيليس_ينفاليد_ملف_ريفيرينك_خطأ` | `mammoth.docx.files.InvalidFileReferenceError` | دالة |
| `ماموث_دوكس_كسملبارسير_بارس_كسمل` | `mammoth.docx.xmlparser.parse_xml` | دالة |
| `ماموث_دوكس_كسملبارسير_كسمل_نص` | `mammoth.docx.xmlparser.XmlText` | دالة |
| `ماموث_دوكس_كسملبارسير_كسمل_يليمينت` | `mammoth.docx.xmlparser.XmlElement` | دالة |
| `ماموث_دوكس_كسملبارسير_كسمل_يليمينت_جد_تشيلد` | `mammoth.docx.xmlparser.XmlElement.find_child` | دالة |
| `ماموث_دوكس_كسملبارسير_كسمل_يليمينت_جد_تشيلد_ور_نول` | `mammoth.docx.xmlparser.XmlElement.find_child_or_null` | دالة |
| `ماموث_دوكس_كسملبارسير_كسمل_يليمينت_جد_تشيلدرين` | `mammoth.docx.xmlparser.XmlElement.find_children` | دالة |
| `ماموث_دوكس_كسملبارسير_كسمل_يليمينت_قائمة` | `mammoth.docx.xmlparser.XmlElementList` | دالة |
| `ماموث_دوكس_كسملبارسير_كسمل_يليمينت_قائمة_جد_تشيلدرين` | `mammoth.docx.xmlparser.XmlElementList.find_children` | دالة |
| `ماموث_دوكس_كسملبارسير_نود_أنواع` | `mammoth.docx.xmlparser.node_types` | دالة |
| `ماموث_دوكس_كسملبارسير_نول_كسمل_يليمينت` | `mammoth.docx.xmlparser.NullXmlElement` | دالة |
| `ماموث_دوكس_كسملبارسير_نول_كسمل_يليمينت_جد_تشيلد` | `mammoth.docx.xmlparser.NullXmlElement.find_child` | دالة |
| `ماموث_دوكس_كسملبارسير_نول_كسمل_يليمينت_جد_تشيلد_ور_نول` | `mammoth.docx.xmlparser.NullXmlElement.find_child_or_null` | دالة |
| `ماموث_دوكس_كسملبارسير_يليمينت` | `mammoth.docx.xmlparser.element` | دالة |
| `ماموث_دوكس_كومبليكس_فيلدس_بداية` | `mammoth.docx.complex_fields.Begin` | دالة |
| `ماموث_دوكس_كومبليكس_فيلدس_بداية_2` | `mammoth.docx.complex_fields.begin` | دالة |
| `ماموث_دوكس_كومبليكس_فيلدس_تشيكبوكس` | `mammoth.docx.complex_fields.Checkbox` | دالة |
| `ماموث_دوكس_كومبليكس_فيلدس_تشيكبوكس_2` | `mammoth.docx.complex_fields.checkbox` | دالة |
| `ماموث_دوكس_كومبليكس_فيلدس_هيبيرلينك` | `mammoth.docx.complex_fields.Hyperlink` | دالة |
| `ماموث_دوكس_كومبليكس_فيلدس_هيبيرلينك_2` | `mammoth.docx.complex_fields.hyperlink` | دالة |
| `ماموث_دوكس_كومبليكس_فيلدس_ونكنون` | `mammoth.docx.complex_fields.unknown` | دالة |
| `ماموث_دوكس_كومينتس_كسمل_اقرأ_كومينتس_كسمل_يليمينت` | `mammoth.docx.comments_xml.read_comments_xml_element` | دالة |
| `ماموث_دوكس_كونتينت_أنواع_كسمل_اقرأ_كونتينت_أنواع_كسمل_يليمينت` | `mammoth.docx.content_types_xml.read_content_types_xml_element` | دالة |
| `ماموث_دوكس_نومبيرينج_كسمل_اقرأ_نومبيرينج_كسمل_يليمينت` | `mammoth.docx.numbering_xml.read_numbering_xml_element` | دالة |
| `ماموث_دوكس_نومبيرينج_كسمل_نومبيرينج` | `mammoth.docx.numbering_xml.Numbering` | دالة |
| `ماموث_دوكس_نومبيرينج_كسمل_نومبيرينج_جد_ليفيل` | `mammoth.docx.numbering_xml.Numbering.find_level` | دالة |
| `ماموث_دوكس_نومبيرينج_كسمل_نومبيرينج_جد_ليفيل_حسب_باراجراف_ستيل_يد` | `mammoth.docx.numbering_xml.Numbering.find_level_by_paragraph_style_id` | دالة |
| `ماموث_دوكس_وريس_ريبلاك_فراجمينت` | `mammoth.docx.uris.replace_fragment` | دالة |
| `ماموث_دوكس_وريس_وري_إلى_اضمم_ينتري_اسم` | `mammoth.docx.uris.uri_to_zip_entry_name` | دالة |
| `ماموث_دوكس_وفيك_كسمل_اقرأ` | `mammoth.docx.office_xml.read` | دالة |
| `ماموث_دوكومينت_ماتشيرس_باراجراف` | `mammoth.document_matchers.paragraph` | دالة |
| `ماموث_دوكومينت_ماتشيرس_باراجراف_ماتشير` | `mammoth.document_matchers.ParagraphMatcher` | دالة |
| `ماموث_دوكومينت_ماتشيرس_بريك_ماتشير` | `mammoth.document_matchers.BreakMatcher` | دالة |
| `ماموث_دوكومينت_ماتشيرس_بولد` | `mammoth.document_matchers.bold` | دالة |
| `ماموث_دوكومينت_ماتشيرس_تابل` | `mammoth.document_matchers.table` | دالة |
| `ماموث_دوكومينت_ماتشيرس_تابل_ماتشير` | `mammoth.document_matchers.TableMatcher` | دالة |
| `ماموث_دوكومينت_ماتشيرس_ستارتس_ويث` | `mammoth.document_matchers.starts_with` | دالة |
| `ماموث_دوكومينت_ماتشيرس_ستريكيثراوغ` | `mammoth.document_matchers.strikethrough` | دالة |
| `ماموث_دوكومينت_ماتشيرس_سمال_كابس` | `mammoth.document_matchers.small_caps` | دالة |
| `ماموث_دوكومينت_ماتشيرس_شغّل` | `mammoth.document_matchers.run` | دالة |
| `ماموث_دوكومينت_ماتشيرس_شغّل_ماتشير` | `mammoth.document_matchers.RunMatcher` | دالة |
| `ماموث_دوكومينت_ماتشيرس_كل_كابس` | `mammoth.document_matchers.all_caps` | دالة |
| `ماموث_دوكومينت_ماتشيرس_كومينت_ريفيرينك` | `mammoth.document_matchers.comment_reference` | دالة |
| `ماموث_دوكومينت_ماتشيرس_نص_ماتشير` | `mammoth.document_matchers.StringMatcher` | دالة |
| `ماموث_دوكومينت_ماتشيرس_نص_ماتشير_مطابقات` | `mammoth.document_matchers.StringMatcher.matches` | دالة |
| `ماموث_دوكومينت_ماتشيرس_هيغليغت` | `mammoth.document_matchers.highlight` | دالة |
| `ماموث_دوكومينت_ماتشيرس_هيغليغت_ماتشير` | `mammoth.document_matchers.HighlightMatcher` | دالة |
| `ماموث_دوكومينت_ماتشيرس_ونديرلين` | `mammoth.document_matchers.underline` | دالة |
| `ماموث_دوكومينت_ماتشيرس_يتاليك` | `mammoth.document_matchers.italic` | دالة |
| `ماموث_دوكومينت_ماتشيرس_يكوال_إلى` | `mammoth.document_matchers.equal_to` | دالة |
| `ماموث_دوكومينتس_باراجراف` | `mammoth.documents.Paragraph` | دالة |
| `ماموث_دوكومينتس_باراجراف_2` | `mammoth.documents.paragraph` | دالة |
| `ماموث_دوكومينتس_باراجراف_يندينت` | `mammoth.documents.ParagraphIndent` | دالة |
| `ماموث_دوكومينتس_باراجراف_يندينت_2` | `mammoth.documents.paragraph_indent` | دالة |
| `ماموث_دوكومينتس_بريك` | `mammoth.documents.Break` | دالة |
| `ماموث_دوكومينتس_بوكمارك` | `mammoth.documents.Bookmark` | دالة |
| `ماموث_دوكومينتس_تاب` | `mammoth.documents.Tab` | دالة |
| `ماموث_دوكومينتس_تاب_2` | `mammoth.documents.tab` | دالة |
| `ماموث_دوكومينتس_تابل` | `mammoth.documents.Table` | دالة |
| `ماموث_دوكومينتس_تابل_2` | `mammoth.documents.table` | دالة |
| `ماموث_دوكومينتس_تابل_رو` | `mammoth.documents.TableRow` | دالة |
| `ماموث_دوكومينتس_تابل_رو_2` | `mammoth.documents.table_row` | دالة |
| `ماموث_دوكومينتس_تابل_سيل` | `mammoth.documents.TableCell` | دالة |
| `ماموث_دوكومينتس_تابل_سيل_2` | `mammoth.documents.table_cell` | دالة |
| `ماموث_دوكومينتس_تابل_سيل_ونميرجيد` | `mammoth.documents.TableCellUnmerged` | دالة |
| `ماموث_دوكومينتس_تابل_سيل_ونميرجيد_2` | `mammoth.documents.table_cell_unmerged` | دالة |
| `ماموث_دوكومينتس_تابل_سيل_ونميرجيد_انسخ` | `mammoth.documents.TableCellUnmerged.copy` | دالة |
| `ماموث_دوكومينتس_تشيكبوكس` | `mammoth.documents.Checkbox` | دالة |
| `ماموث_دوكومينتس_دوكومينت` | `mammoth.documents.Document` | دالة |
| `ماموث_دوكومينتس_دوكومينت_2` | `mammoth.documents.document` | دالة |
| `ماموث_دوكومينتس_شغّل` | `mammoth.documents.Run` | دالة |
| `ماموث_دوكومينتس_شغّل_2` | `mammoth.documents.run` | دالة |
| `ماموث_دوكومينتس_فيرتيكال_اليجنمينت` | `mammoth.documents.VerticalAlignment` | دالة |
| `ماموث_دوكومينتس_كومينت` | `mammoth.documents.Comment` | دالة |
| `ماموث_دوكومينتس_كومينت_2` | `mammoth.documents.comment` | دالة |
| `ماموث_دوكومينتس_كومينت_ريفيرينك` | `mammoth.documents.CommentReference` | دالة |
| `ماموث_دوكومينتس_نص` | `mammoth.documents.Text` | دالة |
| `ماموث_دوكومينتس_نوت` | `mammoth.documents.Note` | دالة |
| `ماموث_دوكومينتس_نوت_ريفيرينك` | `mammoth.documents.NoteReference` | دالة |
| `ماموث_دوكومينتس_نوتيس` | `mammoth.documents.Notes` | دالة |
| `ماموث_دوكومينتس_نوتيس_2` | `mammoth.documents.notes` | دالة |
| `ماموث_دوكومينتس_نوتيس_جد_نوت` | `mammoth.documents.Notes.find_note` | دالة |
| `ماموث_دوكومينتس_نوتيس_ريسولف` | `mammoth.documents.Notes.resolve` | دالة |
| `ماموث_دوكومينتس_نومبيرينج_ليفيل` | `mammoth.documents.numbering_level` | دالة |
| `ماموث_دوكومينتس_هيبيرلينك` | `mammoth.documents.Hyperlink` | دالة |
| `ماموث_دوكومينتس_هيبيرلينك_2` | `mammoth.documents.hyperlink` | دالة |
| `ماموث_دوكومينتس_يليمينت` | `mammoth.documents.Element` | دالة |
| `ماموث_دوكومينتس_يليمينت_انسخ` | `mammoth.documents.Element.copy` | دالة |
| `ماموث_دوكومينتس_يليمينت_فيسيتور` | `mammoth.documents.element_visitor` | دالة |
| `ماموث_دوكومينتس_يماج` | `mammoth.documents.Image` | دالة |
| `ماموث_دوكومينتس_يملك_تشيلدرين` | `mammoth.documents.HasChildren` | دالة |
| `ماموث_دوكومينتس_يندينت` | `mammoth.documents.Indent` | دالة |
| `ماموث_راو_نص_يكستراكت_راو_نص_فروم_يليمينت` | `mammoth.raw_text.extract_raw_text_from_element` | دالة |
| `ماموث_ريسولتس_سوكسيس` | `mammoth.results.success` | دالة |
| `ماموث_ريسولتس_طبّق` | `mammoth.results.map` | دالة |
| `ماموث_ريسولتس_كومبين` | `mammoth.results.combine` | دالة |
| `ماموث_ريسولتس_ميساج` | `mammoth.results.Message` | دالة |
| `ماموث_ريسولتس_نتيجة` | `mammoth.results.Result` | دالة |
| `ماموث_ريسولتس_نتيجة_بيند` | `mammoth.results.Result.bind` | دالة |
| `ماموث_ريسولتس_نتيجة_طبّق` | `mammoth.results.Result.map` | دالة |
| `ماموث_ريسولتس_وارنينج` | `mammoth.results.warning` | دالة |
| `ماموث_زيبس_اربط_مسار` | `mammoth.zips.join_path` | دالة |
| `ماموث_زيبس_افتح_اضمم` | `mammoth.zips.open_zip` | دالة |
| `ماموث_زيبس_حدّث_اضمم` | `mammoth.zips.update_zip` | دالة |
| `ماموث_زيبس_قسّم_مسار` | `mammoth.zips.split_path` | دالة |
| `ماموث_ستيليس_بارسير_اقرأ_ستيل_مابينج` | `mammoth.styles.parser.read_style_mapping` | دالة |
| `ماموث_ستيليس_بارسير_توكين_بارسير_بارس_نص` | `mammoth.styles.parser.token_parser.parse_string` | دالة |
| `ماموث_ستيليس_بارسير_توكين_بارسير_بارس_يدينتيفير` | `mammoth.styles.parser.token_parser.parse_identifier` | دالة |
| `ماموث_ستيليس_بارسير_توكين_بارسير_تري_بارس_كلاس_اسم` | `mammoth.styles.parser.token_parser.try_parse_class_name` | دالة |
| `ماموث_ستيليس_بارسير_توكين_بارسير_ديكود_يسكاب_سيكوينسيس` | `mammoth.styles.parser.token_parser.decode_escape_sequences` | دالة |
| `ماموث_ستيليس_بارسير_توكين_مكرر_توكين_مكرر` | `mammoth.styles.parser.token_iterator.TokenIterator` | دالة |
| `ماموث_ستيليس_بارسير_توكين_مكرر_توكين_مكرر_اطّلع_توكين_نوع` | `mammoth.styles.parser.token_iterator.TokenIterator.peek_token_type` | دالة |
| `ماموث_ستيليس_بارسير_توكين_مكرر_توكين_مكرر_التالي_قيمة` | `mammoth.styles.parser.token_iterator.TokenIterator.next_value` | دالة |
| `ماموث_ستيليس_بارسير_توكين_مكرر_توكين_مكرر_تري_سكيب` | `mammoth.styles.parser.token_iterator.TokenIterator.try_skip` | دالة |
| `ماموث_ستيليس_بارسير_توكين_مكرر_توكين_مكرر_تري_سكيب_كثير` | `mammoth.styles.parser.token_iterator.TokenIterator.try_skip_many` | دالة |
| `ماموث_ستيليس_بارسير_توكين_مكرر_توكين_مكرر_سكيب` | `mammoth.styles.parser.token_iterator.TokenIterator.skip` | دالة |
| `ماموث_ستيليس_بارسير_توكين_مكرر_توكين_مكرر_يس_التالي` | `mammoth.styles.parser.token_iterator.TokenIterator.is_next` | دالة |
| `ماموث_ستيليس_بارسير_توكينيسير_توكين` | `mammoth.styles.parser.tokeniser.Token` | دالة |
| `ماموث_ستيليس_بارسير_توكينيسير_توكين_نوع` | `mammoth.styles.parser.tokeniser.TokenType` | دالة |
| `ماموث_ستيليس_بارسير_توكينيسير_ريجيكس_توكينيسير` | `mammoth.styles.parser.tokeniser.regex_tokeniser` | دالة |
| `ماموث_ستيليس_بارسير_دوكومينت_ماتشير_بارسير_بارس_دوكومينت_ماتشير` | `mammoth.styles.parser.document_matcher_parser.parse_document_matcher` | دالة |
| `ماموث_ستيليس_بارسير_ستيل_مابينج_بارسير_بارس_ستيل_مابينج` | `mammoth.styles.parser.style_mapping_parser.parse_style_mapping` | دالة |
| `ماموث_ستيليس_بارسير_هتمل_مسار_بارسير_بارس_هتمل_مسار` | `mammoth.styles.parser.html_path_parser.parse_html_path` | دالة |
| `ماموث_ستيليس_بارسير_يرورس_سطر_بارس_خطأ` | `mammoth.styles.parser.errors.LineParseError` | دالة |
| `ماموث_ستيليس_ستيل` | `mammoth.styles.Style` | دالة |
| `ماموث_ستيليس_ستيل_2` | `mammoth.styles.style` | دالة |
| `ماموث_كلي_مين` | `mammoth.cli.main` | دالة |
| `ماموث_كلي_يماج_وريتير` | `mammoth.cli.ImageWriter` | دالة |
| `ماموث_كونفيرت` | `mammoth.convert` | دالة |
| `ماموث_كونفيرت_إلى_ماركدون` | `mammoth.convert_to_markdown` | دالة |
| `ماموث_كونفيرت_إلى_هتمل` | `mammoth.convert_to_html` | دالة |
| `ماموث_كونفيرسيون_كونفيرت_دوكومينت_يليمينت_إلى_هتمل` | `mammoth.conversion.convert_document_element_to_html` | دالة |
| `ماموث_كونفيرسيون_هيغليغت` | `mammoth.conversion.Highlight` | دالة |
| `ماموث_ليستس_جد_فهرس` | `mammoth.lists.find_index` | دالة |
| `ماموث_ليستس_سطّح` | `mammoth.lists.flatten` | دالة |
| `ماموث_ليستس_صفّي` | `mammoth.lists.filter` | دالة |
| `ماموث_ليستس_طبّق` | `mammoth.lists.map` | دالة |
| `ماموث_ليستس_فريد` | `mammoth.lists.unique` | دالة |
| `ماموث_ليستس_فلات_طبّق` | `mammoth.lists.flat_map` | دالة |
| `ماموث_هتمل_اطوِ` | `mammoth.html.collapse` | دالة |
| `ماموث_هتمل_اكتب` | `mammoth.html.write` | دالة |
| `ماموث_هتمل_باثس_مسار` | `mammoth.html_paths.path` | دالة |
| `ماموث_هتمل_باثس_هتمل_مسار` | `mammoth.html_paths.HtmlPath` | دالة |
| `ماموث_هتمل_باثس_هتمل_مسار_وراب` | `mammoth.html_paths.HtmlPath.wrap` | دالة |
| `ماموث_هتمل_باثس_هتمل_مسار_يليمينت` | `mammoth.html_paths.HtmlPathElement` | دالة |
| `ماموث_هتمل_باثس_هتمل_مسار_يليمينت_وراب` | `mammoth.html_paths.HtmlPathElement.wrap` | دالة |
| `ماموث_هتمل_باثس_هتمل_مسار_يليمينت_وراب_نوديس` | `mammoth.html_paths.HtmlPathElement.wrap_nodes` | دالة |
| `ماموث_هتمل_باثس_يجنور` | `mammoth.html_paths.ignore` | دالة |
| `ماموث_هتمل_باثس_يجنور_وراب` | `mammoth.html_paths.ignore.wrap` | دالة |
| `ماموث_هتمل_باثس_يليمينت` | `mammoth.html_paths.element` | دالة |
| `ماموث_هتمل_تاج` | `mammoth.html.tag` | دالة |
| `ماموث_هتمل_ستريب_يمبتي` | `mammoth.html.StripEmpty` | دالة |
| `ماموث_هتمل_ستريب_يمبتي_2` | `mammoth.html.strip_empty` | دالة |
| `ماموث_هتمل_ستريب_يمبتي_فيسيت_فورك_اكتب` | `mammoth.html.StripEmpty.visit_force_write` | دالة |
| `ماموث_هتمل_ستريب_يمبتي_فيسيت_نص_نود` | `mammoth.html.StripEmpty.visit_text_node` | دالة |
| `ماموث_هتمل_ستريب_يمبتي_فيسيت_يليمينت` | `mammoth.html.StripEmpty.visit_element` | دالة |
| `ماموث_هتمل_كولابسيبل_يليمينت` | `mammoth.html.collapsible_element` | دالة |
| `ماموث_هتمل_نص` | `mammoth.html.text` | دالة |
| `ماموث_هتمل_نوديس_تاج` | `mammoth.html.nodes.Tag` | دالة |
| `ماموث_هتمل_نوديس_فورك_اكتب` | `mammoth.html.nodes.ForceWrite` | دالة |
| `ماموث_هتمل_نوديس_نص_نود` | `mammoth.html.nodes.TextNode` | دالة |
| `ماموث_هتمل_نوديس_نود` | `mammoth.html.nodes.Node` | دالة |
| `ماموث_هتمل_نوديس_يليمينت` | `mammoth.html.nodes.Element` | دالة |
| `ماموث_هتمل_نوديس_يليمينت_يس_فويد` | `mammoth.html.nodes.Element.is_void` | دالة |
| `ماموث_هتمل_يليمينت` | `mammoth.html.element` | دالة |
| `ماموث_وريتيرس_ابك_وريتير` | `mammoth.writers.abc.Writer` | دالة |
| `ماموث_وريتيرس_ابك_وريتير_ألحق` | `mammoth.writers.abc.Writer.append` | دالة |
| `ماموث_وريتيرس_ابك_وريتير_اس_نص` | `mammoth.writers.abc.Writer.as_string` | دالة |
| `ماموث_وريتيرس_ابك_وريتير_بدء` | `mammoth.writers.abc.Writer.start` | دالة |
| `ماموث_وريتيرس_ابك_وريتير_سيلف_كلوسينج` | `mammoth.writers.abc.Writer.self_closing` | دالة |
| `ماموث_وريتيرس_ابك_وريتير_نص` | `mammoth.writers.abc.Writer.text` | دالة |
| `ماموث_وريتيرس_ابك_وريتير_نهاية` | `mammoth.writers.abc.Writer.end` | دالة |
| `ماموث_وريتيرس_فورماتس` | `mammoth.writers.formats` | دالة |
| `ماموث_وريتيرس_ماركدون_ماركدون_وريتير` | `mammoth.writers.markdown.MarkdownWriter` | دالة |
| `ماموث_وريتيرس_ماركدون_ماركدون_وريتير_ألحق` | `mammoth.writers.markdown.MarkdownWriter.append` | دالة |
| `ماموث_وريتيرس_ماركدون_ماركدون_وريتير_اس_نص` | `mammoth.writers.markdown.MarkdownWriter.as_string` | دالة |
| `ماموث_وريتيرس_ماركدون_ماركدون_وريتير_بدء` | `mammoth.writers.markdown.MarkdownWriter.start` | دالة |
| `ماموث_وريتيرس_ماركدون_ماركدون_وريتير_سيلف_كلوسينج` | `mammoth.writers.markdown.MarkdownWriter.self_closing` | دالة |
| `ماموث_وريتيرس_ماركدون_ماركدون_وريتير_نص` | `mammoth.writers.markdown.MarkdownWriter.text` | دالة |
| `ماموث_وريتيرس_ماركدون_ماركدون_وريتير_نهاية` | `mammoth.writers.markdown.MarkdownWriter.end` | دالة |
| `ماموث_وريتيرس_هتمل_هتمل_وريتير` | `mammoth.writers.html.HtmlWriter` | دالة |
| `ماموث_وريتيرس_هتمل_هتمل_وريتير_ألحق` | `mammoth.writers.html.HtmlWriter.append` | دالة |
| `ماموث_وريتيرس_هتمل_هتمل_وريتير_اس_نص` | `mammoth.writers.html.HtmlWriter.as_string` | دالة |
| `ماموث_وريتيرس_هتمل_هتمل_وريتير_بدء` | `mammoth.writers.html.HtmlWriter.start` | دالة |
| `ماموث_وريتيرس_هتمل_هتمل_وريتير_سيلف_كلوسينج` | `mammoth.writers.html.HtmlWriter.self_closing` | دالة |
| `ماموث_وريتيرس_هتمل_هتمل_وريتير_نص` | `mammoth.writers.html.HtmlWriter.text` | دالة |
| `ماموث_وريتيرس_هتمل_هتمل_وريتير_نهاية` | `mammoth.writers.html.HtmlWriter.end` | دالة |
| `ماموث_وريتيرس_وريتير` | `mammoth.writers.writer` | دالة |
| `ماموث_ونديرلين_يليمينت` | `mammoth.underline.element` | دالة |
| `ماموث_يكستراكت_راو_نص` | `mammoth.extract_raw_text` | دالة |
| `ماموث_يماجيس_يماج_فيلينام_يكستينسيون` | `mammoth.images.image_filename_extension` | دالة |
| `ماموث_يماجيس_يمج_يليمينت` | `mammoth.images.img_element` | دالة |
| `ماموث_يمبيد_ستيل_طبّق` | `mammoth.embed_style_map` | دالة |
| `ماموث_ستيليس_بارسير_توكينيسير_توكين_نوع_END` | `mammoth.styles.parser.tokeniser.TokenType.END` | ثابت |
| `ماموث_ستيليس_بارسير_توكينيسير_توكين_نوع_سيمبول` | `mammoth.styles.parser.tokeniser.TokenType.SYMBOL` | ثابت |
| `ماموث_ستيليس_بارسير_توكينيسير_توكين_نوع_نص` | `mammoth.styles.parser.tokeniser.TokenType.STRING` | ثابت |
| `ماموث_ستيليس_بارسير_توكينيسير_توكين_نوع_ونتيرميناتيد_نص` | `mammoth.styles.parser.tokeniser.TokenType.UNTERMINATED_STRING` | ثابت |
| `ماموث_ستيليس_بارسير_توكينيسير_توكين_نوع_وهيتيسباك` | `mammoth.styles.parser.tokeniser.TokenType.WHITESPACE` | ثابت |
| `ماموث_ستيليس_بارسير_توكينيسير_توكين_نوع_يدينتيفير` | `mammoth.styles.parser.tokeniser.TokenType.IDENTIFIER` | ثابت |
| `ماموث_ستيليس_بارسير_توكينيسير_توكين_نوع_ينتيجير` | `mammoth.styles.parser.tokeniser.TokenType.INTEGER` | ثابت |
