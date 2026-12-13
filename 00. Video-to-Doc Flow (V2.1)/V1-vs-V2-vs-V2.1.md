# V1 vs V2 vs V2.1 — Same link (VkmUOktYDAU, Call/Bind/Apply)

## V1 — Both sources (Websites + 31k pasted transcript)
- Notebook `58f9a883...`
- Worked first try (paste delay let YouTube index)
- Faithful, flagged gaps, kept quirks (`push`, `h`, `69`, `CreateListFromArrayLike`)
- Cons: slow paste, site spam (`Khám phá thêm`), output needed manual vault reformat

## V2 — Websites-only, vault-format prompt
- Notebook `7fd0d945...`
- First prompt failed: “source excluded (unselected)” — prompted before import finished (button still raw URL)
- Retry after title resolved → worked, vault-ready (Intro/Core/Q1-Q11/Polyfills/Revision/Corrections)
- Flaw: hallucinated literals — `Lion/King, Whale/Queen`, `elements=[1,4]→[a,b,0,1,2]`, `numbers=[4,5,7-9]`, `😎/😍`, `₹/Piyush Agarwal` as fact

## V2.1 — Websites-only + no-invention guard (LOCKED)
- Same notebook, added: “Do not invent literals… mark as not stated”
- Result: same vault structure, gaps marked honestly (`second param not stated`, `animals not stated`, `elements not stated`, `numbers not stated`, `emojis not stated except 🥑`, `Q8 second name transcribed and`, `Q11 person2 age not stated`)
- Matches V1 accuracy, keeps V2 speed/format
- Rule: wait for URL → title before prompting; fallback to pasted transcript only for garbled/Hindi-mix
