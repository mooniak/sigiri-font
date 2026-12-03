## FontSpector report

fontspector version: 1.9.1






## Check results




<details><summary>[13] fonts/ttf/SigiriCANARY-Regular.ttf</summary>
<div>


<details>
    <summary>🔥 <b>FAIL</b> Ensure dotted circle glyph is present and can attach marks. (dotted_circle)</summary>
    <div>








- 🔥 **FAIL** No dotted circle glyph present and font uses a complex shaper [code: missing-dotted-circle-complex]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check that OS/2 fsSelection WWS bit is set correctly. (opentype/fsselection_wws)</summary>
    <div>








- ⚠️ **WARN** OS/2 fsSelection WWS bit is not set, and the font does not have name IDs 21/22 (WWS Family/Subfamily). If the font's naming is WWS-conformant, the WWS bit should be set. [code: no-wws-without-wws-names]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check base characters have non-zero advance width. (base_has_width)</summary>
    <div>








- ⚠️ **WARN** U+200D ZERO WIDTH JOINER has non-zero advance width: 11 [code: non-zero-advance]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check if each glyph has the recommended amount of contours. (contour_count)</summary>
    <div>








- ⚠️ **WARN** This check inspects the glyph outlines and detects the total number of contours in each of them. The expected values are
     inferred from the typical amounts of contours observed in a
     large collection of reference font families. The divergences
     listed below may simply indicate a significantly different
     design on some of your glyphs. On the other hand, some of these
     may flag actual bugs in the font such as glyphs mapped to an
     incorrect codepoint. Please consider reviewing the design and
     codepoint assignment of these to make sure they are correct.


    The following glyphs do not have the recommended number of contours:
* uni0D89 (U+0D89): found 1, expected one of: [2, 3, 4]
* uni0D95 (U+0D95): found 2, expected one of: [3, 4]
* uni0D9B (U+0D9B): found 1, expected one of: [2, 3]
* uni0D9E (U+0D9E): found 1, expected one of: [2, 3, 4]
* uni0D9F (U+0D9F): found 2, expected one of: [1, 3, 5]
* uni0DB7 (U+0DB7): found 2, expected one of: [1, 3, 4]
* uni0DC4 (U+0DC4): found 2, expected one of: [1, 3, 4]
* quotedblbase (U+201E): found 1, expected one of: [2, 6] [code: contour-count]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check math signs have the same width. (math_signs_width)</summary>
    <div>








- ⚠️ **WARN** The most common width is 524 among a set of 6  math glyphs.
The following math glyphs have a different width, though:
width=427: multiply
width=474: plus
width=335: equal
width=511: divide [code: width-outliers]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure indic fonts have the Indian Rupee Sign glyph. (rupee)</summary>
    <div>








- ⚠️ **WARN** Font is missing the Indian Rupee Sign glyph. Please add a glyph for Indian Rupee Sign (₹) at codepoint U+20B9. (Overriden: Sinhala fonts: U+20B9 is optional (Sri Lanka writes රු / Rs)) [code: missing-rupee]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Does the font contain a soft hyphen? (soft_hyphen)</summary>
    <div>








- ⚠️ **WARN** This font has a 'Soft Hyphen' character. [code: softhyphen]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Check font contains no unreachable glyphs (unreachable_glyphs)</summary>
    <div>








- ⚠️ **WARN** The following glyphs could not be reached by codepoint or substitution rules:

* usignsinh.alt2
* uusignsinh.alt2
* .null
* lalith [code: unreachable-glyphs]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure font has overlaps bit set correctly. (overlaps_bit)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have overlaps but the overlaps bit is not set:
* ddhUsinh
* sUusinh
* fUusinh
* yUusinh
* nyjIsinh
* yasign_uusignsinh
* bhRasinh
* llsinh
* jUusinh
* sRasinh
* shRIisinh
* yasign_usignsinh
* kSssinh
* jhUusinh
* ssRsinh
* cUsinh
* ssRIisinh
* mbUusinh
* ddUsinh
* hUsinh
* gRasinh
* jsinh
* shRsinh
* ghRIsinh
* nnUsinh
* sUsinh
* bhUusinh
* vUusinh
* khUusinh
* bhsinh
* tthUusinh
* lsinh
* nUsinh
* kSsUsinh
* dhRasinh
* ttRsinh
* hIisinh
* jUsinh
* mUusinh
* shRIsinh
* kRIisinh
* fRasinh
* ssUusinh
* fsinh
* jnyRsinh
* jhUsinh
* ttUusinh
* pUusinh
* ddRIsinh
* mbUsinh
* sRIisinh
* chUsinh
* tUsinh
* bRsinh
* gsinh
* nDIisinh
* ddUusinh
* hRIsinh
* pRsinh
* ghRasinh
* thsinh
* thUsinh
* bhUsinh
* dhUusinh
* jRIisinh
* hRasinh
* gRsinh
* kRasinh
* yUsinh
* jhRIsinh
* phUusinh
* fRIisinh
* psinh
* uni0D92 (U+0D92)
* shUsinh
* jhRasinh
* fRIsinh
* cRIisinh
* tsinh
* dhRIisinh
* uni0DDD (U+0DDD)
* tRIisinh
* pRIisinh
* tthsinh
* cRasinh
* ghIisinh
* nngUusinh
* tRsinh
* pIisinh
* ttUsinh
* ddhUusinh
* mUsinh
* nnUusinh
* sssinh
* khRasinh
* dhRIsinh
* nDIsinh
* ghUusinh
* nIisinh
* ksinh
* chIsinh
* ttTthUusinh
* hRsinh
* gRIsinh
* bUsinh
* ghUsinh
* dRsinh
* khUsinh
* bRasinh
* bhRIsinh
* vUsinh
* bhRIisinh
* hsinh
* gUsinh
* ddRsinh
* ddRIisinh
* dhRsinh
* jnysinh
* bhIisinh
* shsinh
* khRIsinh
* nysinh
* shIisinh
* fUsinh
* bUusinh
* shRasinh
* kUusinh
* ddhsinh
* nngsinh
* nyjsinh
* gUusinh
* thUusinh
* sRIsinh
* phsinh
* nsinh
* nnsinh
* ddRasinh
* tRasinh
* ssinh
* jRsinh
* cUusinh
* jhRsinh
* bhRsinh
* bRIsinh
* ghsinh
* hUusinh
* hRIisinh
* phUsinh
* chIisinh
* tUusinh
* dDhUsinh
* ndsinh
* nUusinh
* bRIisinh
* gIisinh
* cRIsinh
* ghRIisinh
* dsinh
* ysinh
* nDsinh
* ttTthsinh
* tIisinh
* llIisinh
* kUsinh
* tthUsinh
* dhUsinh
* ssUsinh
* sRsinh
* fRsinh
* nngIisinh
* tRIsinh
* jhRIisinh
* shUusinh
* chsinh
* kRIsinh
* aasign_viramasinh
* gRIisinh
* yasign_viramasinh
* kIisinh
* pUsinh
* kSsUusinh
* khRsinh
* jRIsinh
* sIisinh
* jIsinh
* ttTthUsinh
* jIisinh
* nyjIisinh [code: no-overlaps-bit]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure fonts have ScriptLangTags declared on the 'meta' table. (googlefonts/meta/script_lang_tags)</summary>
    <div>








- ⚠️ **WARN** This font file does not have a 'meta' table. [code: lacks-meta-table]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Do any segments have colinear vectors? (outline_colinear_vectors)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have colinear vectors:

* uni0DAB (U+0DAB): from (197.0, 379.0) to (197.0, 318.0) is colinear with segment from (197.0, 318.0) to (197.0, 315.0)
* nnsinh: from (197.0, 379.0) to (197.0, 318.0) is colinear with segment from (197.0, 318.0) to (197.0, 315.0)
* nnIsinh: from (197.0, 379.0) to (197.0, 318.0) is colinear with segment from (197.0, 318.0) to (197.0, 315.0)
* vIsinh: from (395.0, 451.0) to (395.0, 331.0) is colinear with segment from (395.0, 331.0) to (394.0, 270.0)
* kVIsinh: from (982.0, 451.0) to (982.0, 331.0) is colinear with segment from (982.0, 331.0) to (981.0, 270.0)
* tVIsinh: from (940.0, 451.0) to (940.0, 331.0) is colinear with segment from (940.0, 331.0) to (939.0, 270.0)
* nVIsinh: from (934.0, 451.0) to (934.0, 331.0) is colinear with segment from (934.0, 331.0) to (933.0, 270.0)
* dVIsinh: from (602.0, 451.0) to (602.0, 331.0) is colinear with segment from (602.0, 331.0) to (601.0, 270.0)
* nnIisinh: from (197.0, 379.0) to (197.0, 318.0) is colinear with segment from (197.0, 318.0) to (197.0, 315.0)
* vIisinh: from (395.0, 451.0) to (395.0, 331.0) is colinear with segment from (395.0, 331.0) to (394.0, 270.0)
* kVIisinh: from (982.0, 451.0) to (982.0, 331.0) is colinear with segment from (982.0, 331.0) to (981.0, 270.0)
* tVIisinh: from (940.0, 451.0) to (940.0, 331.0) is colinear with segment from (940.0, 331.0) to (939.0, 270.0)
* nVIisinh: from (933.0, 451.0) to (933.0, 331.0) is colinear with segment from (933.0, 331.0) to (932.0, 270.0)
* dVIisinh: from (602.0, 451.0) to (602.0, 331.0) is colinear with segment from (602.0, 331.0) to (601.0, 270.0)
* nnUsinh: from (198.0, 379.0) to (198.0, 318.0) is colinear with segment from (198.0, 318.0) to (198.0, 315.0)
* nnUusinh: from (197.0, 379.0) to (197.0, 318.0) is colinear with segment from (197.0, 318.0) to (197.0, 315.0)
* vRIsinh: from (395.0, 451.0) to (395.0, 331.0) is colinear with segment from (395.0, 331.0) to (394.0, 270.0)
* vRIisinh: from (395.0, 451.0) to (395.0, 331.0) is colinear with segment from (395.0, 331.0) to (394.0, 270.0) [code: found-colinear-vectors]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Do outlines contain any jaggy segments? (outline_jaggy_segments)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have jaggy segments:

* uni0D88 (U+0D88): Line(Line { p0: (938.0, 456.0), p1: (770.0, 414.0) })/Line(Line { p0: (770.0, 414.0), p1: (938.0, 414.0) }) = 14.036243467926484 degrees
* uni0D88 (U+0D88): Line(Line { p0: (620.0, 414.0), p1: (793.0, 456.0) })/Line(Line { p0: (793.0, 456.0), p1: (617.0, 456.0) }) = 13.64595127922074 degrees
* uni0DAA (U+0DAA): Quad(QuadBez { p0: (436.0, 365.5), p1: (413.0, 386.0), p2: (406.0, 415.0) })/Line(Line { p0: (406.0, 415.0), p1: (406.0, 270.0) }) = 13.570434385161501 degrees
* uni0DB7 (U+0DB7): Line(Line { p0: (406.0, 499.0), p1: (406.0, 409.0) })/Quad(QuadBez { p0: (406.0, 409.0), p1: (422.0, 478.0), p2: (461.5, 512.5) }) = 13.055247223796618 degrees
* uni0DC4 (U+0DC4): Line(Line { p0: (363.0, 499.0), p1: (363.0, 409.0) })/Quad(QuadBez { p0: (363.0, 409.0), p1: (379.0, 478.0), p2: (418.5, 512.5) }) = 13.055247223796618 degrees
* uni0DD1 (U+0DD1): Line(Line { p0: (341.0, 456.0), p1: (173.0, 414.0) })/Line(Line { p0: (173.0, 414.0), p1: (341.0, 414.0) }) = 14.036243467926484 degrees
* uni0DD1 (U+0DD1): Line(Line { p0: (23.0, 414.0), p1: (196.0, 456.0) })/Line(Line { p0: (196.0, 456.0), p1: (20.0, 456.0) }) = 13.64595127922074 degrees
* uni0DD4 (U+0DD4): Quad(QuadBez { p0: (-55.0, 180.0), p1: (-41.0, 211.0), p2: (-35.0, 236.0) })/Line(Line { p0: (-35.0, 236.0), p1: (-35.0, -197.0) }) = 13.495733280795838 degrees
* usignsinh.alt: Quad(QuadBez { p0: (-55.0, 180.0), p1: (-41.0, 211.0), p2: (-35.0, 236.0) })/Line(Line { p0: (-35.0, 236.0), p1: (-35.0, -197.0) }) = 13.495733280795838 degrees
* usignsinh.alt2: Quad(QuadBez { p0: (-55.0, 180.0), p1: (-41.0, 211.0), p2: (-35.0, 236.0) })/Line(Line { p0: (-35.0, 236.0), p1: (-35.0, -197.0) }) = 13.495733280795838 degrees
* usignsinh.alt3: Quad(QuadBez { p0: (-55.0, 180.0), p1: (-41.0, 211.0), p2: (-35.0, 236.0) })/Line(Line { p0: (-35.0, 236.0), p1: (-35.0, -197.0) }) = 13.495733280795838 degrees
* ddhsinh: Quad(QuadBez { p0: (436.0, 365.5), p1: (413.0, 386.0), p2: (406.0, 415.0) })/Line(Line { p0: (406.0, 415.0), p1: (406.0, 270.0) }) = 13.570434385161501 degrees
* bhsinh: Line(Line { p0: (406.0, 499.0), p1: (406.0, 409.0) })/Quad(QuadBez { p0: (406.0, 409.0), p1: (422.0, 478.0), p2: (461.5, 512.5) }) = 13.055247223796618 degrees
* hsinh: Line(Line { p0: (363.0, 499.0), p1: (363.0, 409.0) })/Quad(QuadBez { p0: (363.0, 409.0), p1: (379.0, 478.0), p2: (418.5, 512.5) }) = 13.055247223796618 degrees
* ddhIsinh: Quad(QuadBez { p0: (436.0, 365.5), p1: (413.0, 386.0), p2: (406.0, 415.0) })/Line(Line { p0: (406.0, 415.0), p1: (406.0, 270.0) }) = 13.570434385161501 degrees
* bhIsinh: Line(Line { p0: (406.0, 499.0), p1: (406.0, 409.0) })/Quad(QuadBez { p0: (406.0, 409.0), p1: (422.0, 478.0), p2: (461.5, 512.5) }) = 13.055247223796618 degrees
* hIsinh: Line(Line { p0: (363.0, 499.0), p1: (363.0, 409.0) })/Quad(QuadBez { p0: (363.0, 409.0), p1: (379.0, 478.0), p2: (418.5, 512.5) }) = 13.055247223796618 degrees
* ddhIisinh: Quad(QuadBez { p0: (436.0, 365.5), p1: (413.0, 386.0), p2: (406.0, 415.0) })/Line(Line { p0: (406.0, 415.0), p1: (406.0, 270.0) }) = 13.570434385161501 degrees
* bhIisinh: Line(Line { p0: (406.0, 499.0), p1: (406.0, 409.0) })/Quad(QuadBez { p0: (406.0, 409.0), p1: (422.0, 478.0), p2: (461.5, 512.5) }) = 13.055247223796618 degrees
* hIisinh: Line(Line { p0: (363.0, 499.0), p1: (363.0, 409.0) })/Quad(QuadBez { p0: (363.0, 409.0), p1: (379.0, 478.0), p2: (418.5, 512.5) }) = 13.055247223796618 degrees
* khUsinh: Quad(QuadBez { p0: (642.0, 181.0), p1: (656.0, 212.0), p2: (662.0, 237.0) })/Line(Line { p0: (662.0, 237.0), p1: (662.0, -196.0) }) = 13.495733280795838 degrees
* ghUsinh: Quad(QuadBez { p0: (780.0, 180.0), p1: (794.0, 211.0), p2: (800.0, 236.0) })/Line(Line { p0: (800.0, 236.0), p1: (800.0, -197.0) }) = 13.495733280795838 degrees
* cUsinh: Quad(QuadBez { p0: (657.0, 180.0), p1: (671.0, 211.0), p2: (677.0, 236.0) })/Line(Line { p0: (677.0, 236.0), p1: (677.0, -197.0) }) = 13.495733280795838 degrees
* chUsinh: Quad(QuadBez { p0: (720.0, 180.0), p1: (734.0, 211.0), p2: (740.0, 236.0) })/Line(Line { p0: (740.0, 236.0), p1: (740.0, -197.0) }) = 13.495733280795838 degrees
* jUsinh: Quad(QuadBez { p0: (712.0, 181.0), p1: (726.0, 212.0), p2: (732.0, 237.0) })/Line(Line { p0: (732.0, 237.0), p1: (732.0, -196.0) }) = 13.495733280795838 degrees
* jhUsinh: Quad(QuadBez { p0: (1222.0, 180.0), p1: (1236.0, 211.0), p2: (1242.0, 236.0) })/Line(Line { p0: (1242.0, 236.0), p1: (1242.0, -197.0) }) = 13.495733280795838 degrees
* ttUsinh: Quad(QuadBez { p0: (646.0, 180.0), p1: (660.0, 211.0), p2: (666.0, 236.0) })/Line(Line { p0: (666.0, 236.0), p1: (666.0, -197.0) }) = 13.495733280795838 degrees
* tthUsinh: Quad(QuadBez { p0: (642.0, 180.0), p1: (656.0, 211.0), p2: (662.0, 236.0) })/Line(Line { p0: (662.0, 236.0), p1: (662.0, -197.0) }) = 13.495733280795838 degrees
* ddUsinh: Quad(QuadBez { p0: (660.0, 180.0), p1: (674.0, 211.0), p2: (680.0, 236.0) })/Line(Line { p0: (680.0, 236.0), p1: (680.0, -197.0) }) = 13.495733280795838 degrees
* ddhUsinh: Quad(QuadBez { p0: (661.0, 180.0), p1: (675.0, 211.0), p2: (681.0, 236.0) })/Line(Line { p0: (681.0, 236.0), p1: (681.0, -197.0) }) = 13.495733280795838 degrees
* ddhUsinh: Quad(QuadBez { p0: (436.0, 365.5), p1: (413.0, 386.0), p2: (406.0, 415.0) })/Line(Line { p0: (406.0, 415.0), p1: (406.0, 270.0) }) = 13.570434385161501 degrees
* nnUsinh: Quad(QuadBez { p0: (905.0, 181.0), p1: (919.0, 212.0), p2: (925.0, 237.0) })/Line(Line { p0: (925.0, 237.0), p1: (925.0, -196.0) }) = 13.495733280795838 degrees
* thUsinh: Quad(QuadBez { p0: (638.0, 181.0), p1: (652.0, 212.0), p2: (658.0, 237.0) })/Line(Line { p0: (658.0, 237.0), p1: (658.0, -196.0) }) = 13.495733280795838 degrees
* dhUsinh: Quad(QuadBez { p0: (641.0, 180.0), p1: (655.0, 211.0), p2: (661.0, 236.0) })/Line(Line { p0: (661.0, 236.0), p1: (661.0, -197.0) }) = 13.495733280795838 degrees
* nUsinh: Quad(QuadBez { p0: (752.0, 181.0), p1: (766.0, 212.0), p2: (772.0, 237.0) })/Line(Line { p0: (772.0, 237.0), p1: (772.0, -196.0) }) = 13.495733280795838 degrees
* pUsinh: Quad(QuadBez { p0: (711.0, 181.0), p1: (725.0, 212.0), p2: (731.0, 237.0) })/Line(Line { p0: (731.0, 237.0), p1: (731.0, -196.0) }) = 13.495733280795838 degrees
* phUsinh: Quad(QuadBez { p0: (648.0, 180.0), p1: (662.0, 211.0), p2: (668.0, 236.0) })/Line(Line { p0: (668.0, 236.0), p1: (668.0, -197.0) }) = 13.495733280795838 degrees
* bUsinh: Quad(QuadBez { p0: (642.0, 181.0), p1: (656.0, 212.0), p2: (662.0, 237.0) })/Line(Line { p0: (662.0, 237.0), p1: (662.0, -196.0) }) = 13.495733280795838 degrees
* bhUsinh: Line(Line { p0: (406.0, 499.0), p1: (406.0, 409.0) })/Quad(QuadBez { p0: (406.0, 409.0), p1: (422.0, 478.0), p2: (461.5, 512.5) }) = 13.055247223796618 degrees
* mUsinh: Quad(QuadBez { p0: (648.0, 180.0), p1: (662.0, 211.0), p2: (668.0, 236.0) })/Line(Line { p0: (668.0, 236.0), p1: (668.0, -197.0) }) = 13.495733280795838 degrees
* mbUsinh: Quad(QuadBez { p0: (649.0, 181.0), p1: (663.0, 212.0), p2: (669.0, 237.0) })/Line(Line { p0: (669.0, 237.0), p1: (669.0, -196.0) }) = 13.495733280795838 degrees
* yUsinh: Quad(QuadBez { p0: (725.0, 180.0), p1: (739.0, 211.0), p2: (745.0, 236.0) })/Line(Line { p0: (745.0, 236.0), p1: (745.0, -197.0) }) = 13.495733280795838 degrees
* vUsinh: Quad(QuadBez { p0: (642.0, 180.0), p1: (656.0, 211.0), p2: (662.0, 236.0) })/Line(Line { p0: (662.0, 236.0), p1: (662.0, -197.0) }) = 13.495733280795838 degrees
* ssUsinh: Quad(QuadBez { p0: (713.0, 181.0), p1: (727.0, 212.0), p2: (733.0, 237.0) })/Line(Line { p0: (733.0, 237.0), p1: (733.0, -196.0) }) = 13.495733280795838 degrees
* sUsinh: Quad(QuadBez { p0: (780.0, 180.0), p1: (794.0, 211.0), p2: (800.0, 236.0) })/Line(Line { p0: (800.0, 236.0), p1: (800.0, -197.0) }) = 13.495733280795838 degrees
* hUsinh: Quad(QuadBez { p0: (811.0, 180.0), p1: (825.0, 211.0), p2: (831.0, 236.0) })/Line(Line { p0: (831.0, 236.0), p1: (831.0, -197.0) }) = 13.495733280795838 degrees
* hUsinh: Line(Line { p0: (363.0, 499.0), p1: (363.0, 409.0) })/Quad(QuadBez { p0: (363.0, 409.0), p1: (379.0, 478.0), p2: (418.5, 512.5) }) = 13.055247223796618 degrees
* fUsinh: Quad(QuadBez { p0: (695.0, 180.0), p1: (709.0, 211.0), p2: (715.0, 236.0) })/Line(Line { p0: (715.0, 236.0), p1: (715.0, -197.0) }) = 13.495733280795838 degrees
* kSsUsinh: Quad(QuadBez { p0: (1297.0, 181.0), p1: (1311.0, 212.0), p2: (1317.0, 237.0) })/Line(Line { p0: (1317.0, 237.0), p1: (1317.0, -196.0) }) = 13.495733280795838 degrees
* dDhUsinh: Quad(QuadBez { p0: (839.0, 180.0), p1: (853.0, 211.0), p2: (859.0, 236.0) })/Line(Line { p0: (859.0, 236.0), p1: (859.0, -197.0) }) = 13.495733280795838 degrees
* ttTthUsinh: Quad(QuadBez { p0: (838.0, 180.0), p1: (852.0, 211.0), p2: (858.0, 236.0) })/Line(Line { p0: (858.0, 236.0), p1: (858.0, -197.0) }) = 13.495733280795838 degrees
* ddhUusinh: Quad(QuadBez { p0: (436.0, 365.5), p1: (413.0, 386.0), p2: (406.0, 415.0) })/Line(Line { p0: (406.0, 415.0), p1: (406.0, 270.0) }) = 13.570434385161501 degrees
* bhUusinh: Line(Line { p0: (406.0, 499.0), p1: (406.0, 409.0) })/Quad(QuadBez { p0: (406.0, 409.0), p1: (422.0, 478.0), p2: (461.5, 512.5) }) = 13.055247223796618 degrees
* rUusinh: Line(Line { p0: (1029.0, 456.0), p1: (861.0, 414.0) })/Line(Line { p0: (861.0, 414.0), p1: (1029.0, 414.0) }) = 14.036243467926484 degrees
* rUusinh: Line(Line { p0: (711.0, 414.0), p1: (884.0, 456.0) })/Line(Line { p0: (884.0, 456.0), p1: (708.0, 456.0) }) = 13.64595127922074 degrees
* hUusinh: Line(Line { p0: (363.0, 499.0), p1: (363.0, 409.0) })/Quad(QuadBez { p0: (363.0, 409.0), p1: (379.0, 478.0), p2: (418.5, 512.5) }) = 13.055247223796618 degrees
* bhRasinh: Line(Line { p0: (406.0, 499.0), p1: (406.0, 409.0) })/Quad(QuadBez { p0: (406.0, 409.0), p1: (422.0, 478.0), p2: (461.5, 512.5) }) = 13.055247223796618 degrees
* hRasinh: Line(Line { p0: (363.0, 499.0), p1: (363.0, 409.0) })/Quad(QuadBez { p0: (363.0, 409.0), p1: (379.0, 478.0), p2: (418.5, 512.5) }) = 13.055247223796618 degrees
* bhRsinh: Line(Line { p0: (406.0, 499.0), p1: (406.0, 409.0) })/Quad(QuadBez { p0: (406.0, 409.0), p1: (422.0, 478.0), p2: (461.5, 512.5) }) = 13.055247223796618 degrees
* hRsinh: Line(Line { p0: (363.0, 498.0), p1: (363.0, 408.0) })/Quad(QuadBez { p0: (363.0, 408.0), p1: (379.0, 477.0), p2: (418.5, 511.5) }) = 13.055247223796618 degrees
* bhRIsinh: Line(Line { p0: (406.0, 499.0), p1: (406.0, 409.0) })/Quad(QuadBez { p0: (406.0, 409.0), p1: (422.0, 478.0), p2: (461.5, 512.5) }) = 13.055247223796618 degrees
* hRIsinh: Line(Line { p0: (363.0, 499.0), p1: (363.0, 409.0) })/Quad(QuadBez { p0: (363.0, 409.0), p1: (379.0, 478.0), p2: (418.5, 512.5) }) = 13.055247223796618 degrees
* bhRIisinh: Line(Line { p0: (406.0, 499.0), p1: (406.0, 409.0) })/Quad(QuadBez { p0: (406.0, 409.0), p1: (422.0, 478.0), p2: (461.5, 512.5) }) = 13.055247223796618 degrees
* hRIisinh: Line(Line { p0: (363.0, 499.0), p1: (363.0, 409.0) })/Quad(QuadBez { p0: (363.0, 409.0), p1: (379.0, 478.0), p2: (418.5, 512.5) }) = 13.055247223796618 degrees
* yasign_usignsinh: Quad(QuadBez { p0: (556.0, 180.0), p1: (570.0, 211.0), p2: (576.0, 236.0) })/Line(Line { p0: (576.0, 236.0), p1: (576.0, -197.0) }) = 13.495733280795838 degrees
* lalith: Line(Line { p0: (149.0, 546.0), p1: (115.0, 365.0) })/Quad(QuadBez { p0: (115.0, 365.0), p1: (120.0, 386.0), p2: (127.0, 406.0) }) = 2.753731144244375 degrees
* lalith: Quad(QuadBez { p0: (104.0, 264.0), p1: (104.0, 297.0), p2: (109.0, 329.0) })/Line(Line { p0: (109.0, 329.0), p1: (61.0, 73.0) }) = 1.7389961256349908 degrees [code: found-jaggy-segments]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Do outlines contain any semi-vertical or semi-horizontal lines? (outline_semi_vertical)</summary>
    <div>








- ⚠️ **WARN** The following glyphs have semi-vertical/semi-horizontal lines:

* uni0D9A (U+0D9A): Line(Line { p0: (396.0, 184.0), p1: (395.0, 346.0) }) (angle: 90.35 degrees, expected: 90.00 degrees)
* uni0DA4 (U+0DA4): Line(Line { p0: (1310.0, 417.0), p1: (1311.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* uni0DA5 (U+0DA5): Line(Line { p0: (1282.0, 416.0), p1: (1283.0, 300.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* uni0DAA (U+0DAA): Line(Line { p0: (517.0, 194.0), p1: (516.0, 341.0) }) (angle: 90.39 degrees, expected: 90.00 degrees)
* uni0DAF (U+0DAF): Line(Line { p0: (529.0, 417.0), p1: (530.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* uni0DB3 (U+0DB3): Line(Line { p0: (729.0, 417.0), p1: (730.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* uni0DB5 (U+0DB5): Line(Line { p0: (395.0, 394.0), p1: (394.0, 270.0) }) (angle: -90.46 degrees, expected: -90.00 degrees)
* uni0DB6 (U+0DB6): Line(Line { p0: (499.0, 188.0), p1: (498.0, 468.0) }) (angle: 90.20 degrees, expected: 90.00 degrees)
* nDasinh: Line(Line { p0: (1066.0, 417.0), p1: (1067.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ksinh: Line(Line { p0: (396.0, 184.0), p1: (395.0, 346.0) }) (angle: 90.35 degrees, expected: 90.00 degrees)
* nysinh: Line(Line { p0: (1310.0, 417.0), p1: (1311.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* jnysinh: Line(Line { p0: (1282.0, 416.0), p1: (1283.0, 300.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ddhsinh: Line(Line { p0: (517.0, 194.0), p1: (516.0, 341.0) }) (angle: 90.39 degrees, expected: 90.00 degrees)
* dsinh: Line(Line { p0: (529.0, 417.0), p1: (530.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ndsinh: Line(Line { p0: (729.0, 417.0), p1: (730.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* phsinh: Line(Line { p0: (395.0, 394.0), p1: (394.0, 270.0) }) (angle: -90.46 degrees, expected: -90.00 degrees)
* nDsinh: Line(Line { p0: (1066.0, 417.0), p1: (1067.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* kIsinh: Line(Line { p0: (396.0, 184.0), p1: (395.0, 346.0) }) (angle: 90.35 degrees, expected: 90.00 degrees)
* nyIsinh: Line(Line { p0: (1310.0, 417.0), p1: (1311.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* jnyIsinh: Line(Line { p0: (1282.0, 416.0), p1: (1283.0, 300.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ddIsinh: Line(Line { p0: (705.0, 477.0), p1: (706.0, 180.0) }) (angle: -89.81 degrees, expected: -90.00 degrees)
* ddhIsinh: Line(Line { p0: (517.0, 194.0), p1: (516.0, 341.0) }) (angle: 90.39 degrees, expected: 90.00 degrees)
* nnddIsinh: Line(Line { p0: (885.0, 477.0), p1: (886.0, 180.0) }) (angle: -89.81 degrees, expected: -90.00 degrees)
* dIsinh: Line(Line { p0: (529.0, 417.0), p1: (530.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ndIsinh: Line(Line { p0: (729.0, 417.0), p1: (730.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* phIsinh: Line(Line { p0: (395.0, 394.0), p1: (394.0, 270.0) }) (angle: -90.46 degrees, expected: -90.00 degrees)
* nDIsinh: Line(Line { p0: (1066.0, 418.0), p1: (1067.0, 302.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* kIisinh: Line(Line { p0: (396.0, 184.0), p1: (395.0, 346.0) }) (angle: 90.35 degrees, expected: 90.00 degrees)
* ngIisinh: Line(Line { p0: (494.0, 199.0), p1: (495.0, 426.0) }) (angle: 89.75 degrees, expected: 90.00 degrees)
* nyIisinh: Line(Line { p0: (1310.0, 417.0), p1: (1311.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* jnyIisinh: Line(Line { p0: (1282.0, 416.0), p1: (1283.0, 300.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ddhIisinh: Line(Line { p0: (517.0, 194.0), p1: (516.0, 341.0) }) (angle: 90.39 degrees, expected: 90.00 degrees)
* dIisinh: Line(Line { p0: (529.0, 417.0), p1: (530.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ndIisinh: Line(Line { p0: (729.0, 417.0), p1: (730.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* phIisinh: Line(Line { p0: (395.0, 394.0), p1: (394.0, 270.0) }) (angle: -90.46 degrees, expected: -90.00 degrees)
* nDIisinh: Line(Line { p0: (1066.0, 417.0), p1: (1067.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* kUsinh: Line(Line { p0: (396.0, 184.0), p1: (395.0, 346.0) }) (angle: 90.35 degrees, expected: 90.00 degrees)
* nyUsinh: Line(Line { p0: (1308.0, 417.0), p1: (1309.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* jnyUsinh: Line(Line { p0: (1280.0, 417.0), p1: (1281.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ddhUsinh: Line(Line { p0: (517.0, 194.0), p1: (516.0, 341.0) }) (angle: 90.39 degrees, expected: 90.00 degrees)
* dUsinh: Line(Line { p0: (529.0, 417.0), p1: (530.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ndUsinh: Line(Line { p0: (729.0, 417.0), p1: (730.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* phUsinh: Line(Line { p0: (395.0, 394.0), p1: (394.0, 270.0) }) (angle: -90.46 degrees, expected: -90.00 degrees)
* bUsinh: Line(Line { p0: (499.0, 188.0), p1: (498.0, 468.0) }) (angle: 90.20 degrees, expected: 90.00 degrees)
* llUsinh: Line(Line { p0: (603.0, 394.0), p1: (602.0, 270.0) }) (angle: -90.46 degrees, expected: -90.00 degrees)
* nDUsinh: Line(Line { p0: (1067.0, 417.0), p1: (1068.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* kUusinh: Line(Line { p0: (396.0, 184.0), p1: (395.0, 346.0) }) (angle: 90.35 degrees, expected: 90.00 degrees)
* nyUusinh: Line(Line { p0: (1309.0, 417.0), p1: (1310.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* nyUusinh: Line(Line { p0: (820.0, -22.0), p1: (955.0, -23.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* jnyUusinh: Line(Line { p0: (1282.0, 417.0), p1: (1283.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* jnyUusinh: Line(Line { p0: (793.0, -22.0), p1: (928.0, -23.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* ddhUusinh: Line(Line { p0: (517.0, 194.0), p1: (516.0, 341.0) }) (angle: 90.39 degrees, expected: 90.00 degrees)
* dUusinh: Line(Line { p0: (529.0, 417.0), p1: (530.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* dUusinh: Line(Line { p0: (40.0, -22.0), p1: (175.0, -23.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* ndUusinh: Line(Line { p0: (239.0, -22.0), p1: (374.0, -23.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* ndUusinh: Line(Line { p0: (728.0, 417.0), p1: (729.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* phUusinh: Line(Line { p0: (395.0, 394.0), p1: (394.0, 270.0) }) (angle: -90.46 degrees, expected: -90.00 degrees)
* bUusinh: Line(Line { p0: (499.0, 188.0), p1: (498.0, 468.0) }) (angle: 90.20 degrees, expected: 90.00 degrees)
* llUusinh: Line(Line { p0: (603.0, 394.0), p1: (602.0, 270.0) }) (angle: -90.46 degrees, expected: -90.00 degrees)
* nDUusinh: Line(Line { p0: (1066.0, 417.0), p1: (1067.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* nDUusinh: Line(Line { p0: (577.0, -22.0), p1: (712.0, -23.0) }) (angle: -0.42 degrees, expected: 0.00 degrees)
* kRasinh: Line(Line { p0: (396.0, 184.0), p1: (395.0, 346.0) }) (angle: 90.35 degrees, expected: 90.00 degrees)
* nyRasinh: Line(Line { p0: (1309.0, 417.0), p1: (1310.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* jnyRasinh: Line(Line { p0: (1282.0, 417.0), p1: (1283.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* dRasinh: Line(Line { p0: (529.0, 417.0), p1: (530.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ndRasinh: Line(Line { p0: (728.0, 417.0), p1: (729.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* bRasinh: Line(Line { p0: (499.0, 188.0), p1: (498.0, 468.0) }) (angle: 90.20 degrees, expected: 90.00 degrees)
* nDRasinh: Line(Line { p0: (1066.0, 417.0), p1: (1067.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* nyRsinh: Line(Line { p0: (1309.0, 417.0), p1: (1310.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* jnyRsinh: Line(Line { p0: (1282.0, 417.0), p1: (1283.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* dRsinh: Line(Line { p0: (529.0, 417.0), p1: (530.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* kRIsinh: Line(Line { p0: (396.0, 184.0), p1: (395.0, 346.0) }) (angle: 90.35 degrees, expected: 90.00 degrees)
* nyRIsinh: Line(Line { p0: (1309.0, 417.0), p1: (1310.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* jnyRIsinh: Line(Line { p0: (1282.0, 417.0), p1: (1283.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* ddRIsinh: Line(Line { p0: (705.0, 477.0), p1: (706.0, 180.0) }) (angle: -89.81 degrees, expected: -90.00 degrees)
* dRIsinh: Line(Line { p0: (529.0, 419.0), p1: (530.0, 303.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* nDRIsinh: Line(Line { p0: (1066.0, 419.0), p1: (1067.0, 303.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* kRIisinh: Line(Line { p0: (396.0, 184.0), p1: (395.0, 346.0) }) (angle: 90.35 degrees, expected: 90.00 degrees)
* nyRIisinh: Line(Line { p0: (1309.0, 418.0), p1: (1310.0, 302.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* jnyRIisinh: Line(Line { p0: (1282.0, 417.0), p1: (1283.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* dRIisinh: Line(Line { p0: (529.0, 418.0), p1: (530.0, 302.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* nDRIisinh: Line(Line { p0: (1066.0, 418.0), p1: (1067.0, 302.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* daa._csinh: Line(Line { p0: (529.0, 417.0), p1: (530.0, 301.0) }) (angle: -89.51 degrees, expected: -90.00 degrees)
* five (U+0035): Line(Line { p0: (23.0, 37.0), p1: (24.0, 192.0) }) (angle: 89.63 degrees, expected: 90.00 degrees)
* five (U+0035): Line(Line { p0: (59.0, 333.0), p1: (61.0, 711.0) }) (angle: 89.70 degrees, expected: 90.00 degrees)
* lalith: Line(Line { p0: (913.0, 76.0), p1: (914.0, 222.0) }) (angle: 89.61 degrees, expected: 90.00 degrees) [code: found-semi-vertical]
  
  

</div>
</details>


</div>
</details>


<details><summary>[2] fonts/ttf</summary>
<div>


<details>
    <summary>🔥 <b>FAIL</b> Verify that specific names and specific combined names are unique within the family. (opentype/family/unique_names)</summary>
    <div>








- 🔥 **FAIL** Missing or non-array config key 'unique_name_ids' for opentype/family/unique_names. [code: invalid-config]
  
  

</div>
</details>





<details>
    <summary>⚠️ <b>WARN</b> Ensure Fonts have 'ital' STAT axis. (opentype/STAT/ital_axis)</summary>
    <div>








- ⚠️ **WARN** Static font is missing the 'STAT' table. [code: no-stat-table]
  
  

</div>
</details>


</div>
</details>






### Summary

| 🔥 FAIL | ⚠️ WARN | ℹ️ INFO | ✅ PASS | ⏩ SKIP | 
| ---|---|---|---|---|
| 2 | 13 | 11 | 81 | 50 | 
| 1% | 8% | 7% | 52% | 32% | 



