# AWER — Bilingual File Guide / Երկլեզու ֆայլային ուղեցույց

**Branch:** `main` · **Files:** 20 · **Tree:** `77aea697633c90a1932158ea2b49de50c778523b`

Bilingual file-level inventory. It describes the role of each tracked file without claiming that every implementation detail or runtime behavior has been verified.

Ֆայլերի երկլեզու ցանկ՝ յուրաքանչյուր tracked ֆայլի դերով։ Այն չի պնդում, որ բոլոր implementation մանրամասները կամ runtime վարքը ստուգված են։

## Inventory / Ֆայլերի ցանկ

### `.env.example`
- **HY:** Օժանդակ ֆայլ․ դերը պետք է հաստատել բովանդակությամբ։
- **EN:** Supporting file; its role must be confirmed from contents.
- **Blob:** `e29e29ec9e4654c418e9079005999adb531c381e` · **Bytes:** 379

### `.github/workflows/ci.yml`
- **HY:** GitHub Actions ավտոմատ workflow։
- **EN:** GitHub Actions automation workflow.
- **Blob:** `5805427c004c2dfcaa5e215af44e20205c067060` · **Bytes:** 348

### `.gitignore`
- **HY:** Օժանդակ ֆայլ․ դերը պետք է հաստատել բովանդակությամբ։
- **EN:** Supporting file; its role must be confirmed from contents.
- **Blob:** `38a2227fa64a82e471bc52a1570a21e0aa7b7c22` · **Bytes:** 71

### `api/_lib/providers.js`
- **HY:** JavaScript/TypeScript ծրագրային տրամաբանություն։
- **EN:** JavaScript/TypeScript application logic.
- **Blob:** `4fe43b599cae4953ee2c77b20f3a4a454dd4948c` · **Bytes:** 1970

### `api/_lib/security.js`
- **HY:** JavaScript/TypeScript ծրագրային տրամաբանություն։
- **EN:** JavaScript/TypeScript application logic.
- **Blob:** `5929a8cd09bd3828f808c8a56ba86755df2f6336` · **Bytes:** 1912

### `api/auth/callback.js`
- **HY:** JavaScript/TypeScript ծրագրային տրամաբանություն։
- **EN:** JavaScript/TypeScript application logic.
- **Blob:** `0d3a4db29a454c5a7880fa3fd04edb75c7aa433d` · **Bytes:** 1777

### `api/auth/login.js`
- **HY:** JavaScript/TypeScript ծրագրային տրամաբանություն։
- **EN:** JavaScript/TypeScript application logic.
- **Blob:** `4e413c00865aeabd6e86e979f16056236267ee2c` · **Bytes:** 1022

### `api/auth/logout.js`
- **HY:** JavaScript/TypeScript ծրագրային տրամաբանություն։
- **EN:** JavaScript/TypeScript application logic.
- **Blob:** `1e23b0e8de5d0d71a3b0cb03628cc0aa1b692857` · **Bytes:** 242

### `api/health.js`
- **HY:** JavaScript/TypeScript ծրագրային տրամաբանություն։
- **EN:** JavaScript/TypeScript application logic.
- **Blob:** `d558e7b0884e4bd9e6bac27d2882cd1971120d14` · **Bytes:** 212

### `api/me.js`
- **HY:** JavaScript/TypeScript ծրագրային տրամաբանություն։
- **EN:** JavaScript/TypeScript application logic.
- **Blob:** `44aa520e5bfbf95a2144d883690fc849e21faf27` · **Bytes:** 278

### `api/resources.js`
- **HY:** JavaScript/TypeScript ծրագրային տրամաբանություն։
- **EN:** JavaScript/TypeScript application logic.
- **Blob:** `250c50251ebdf359cdb3828673ef8e279d5d1d4b` · **Bytes:** 538

### `docs/DEPLOYMENT.md`
- **HY:** Տեխնիկական փաստաթուղթ։
- **EN:** Technical documentation.
- **Blob:** `2c492bcfb78aa596a186f85f5d401986944b7c91` · **Bytes:** 825

### `docs/SECURITY.md`
- **HY:** Տեխնիկական փաստաթուղթ։
- **EN:** Technical documentation.
- **Blob:** `fea69892f013f82c20e3d57faec0b295ef2db47e` · **Bytes:** 779

### `index.html`
- **HY:** HTML էջ կամ template։
- **EN:** HTML page or template.
- **Blob:** `c366014400bd5b5bb32ae80ecaa56e4d2455c9cd` · **Bytes:** 401

### `package.json`
- **HY:** Կարգավորման կամ տվյալների ֆայլ։
- **EN:** Configuration or data file.
- **Blob:** `1a90088daef1ec3e0427fc778e827b3beb363438` · **Bytes:** 357

### `README.md`
- **HY:** Նախագծի նկարագրություն և օգտագործման ուղեցույց։
- **EN:** Project overview and usage guide.
- **Blob:** `836df916113d0e687650c8b369dc9bdcf99e13c5` · **Bytes:** 1056

### `src/main.js`
- **HY:** JavaScript/TypeScript ծրագրային տրամաբանություն։
- **EN:** JavaScript/TypeScript application logic.
- **Blob:** `0656630ccbaa07a58789c7c271c4cf0d77343114` · **Bytes:** 5863

### `src/styles.css`
- **HY:** UI ոճեր։
- **EN:** UI styling.
- **Blob:** `7077bea49c1a40554ad97a0b8c426a8f35a073f9` · **Bytes:** 7350

### `tests/security.test.js`
- **HY:** JavaScript/TypeScript ծրագրային տրամաբանություն։
- **EN:** JavaScript/TypeScript application logic.
- **Blob:** `43ed10ca9e33224acfe69f12abc508fed131cf4c` · **Bytes:** 807

### `vercel.json`
- **HY:** Կարգավորման կամ տվյալների ֆայլ։
- **EN:** Configuration or data file.
- **Blob:** `d81b60e75c08730cddde7dd787eb293195b110d5` · **Bytes:** 791

## Line-by-line standard / Տողային չափանիշ

Detailed bilingual line guides should be prepared from the exact source and include physical line ranges, purpose, inputs, outputs, dependencies, side effects, and security implications. Avoid risky inline edits to generated, minified, lock, binary, or data files.

Մանրամասն երկլեզու տողային ուղեցույցները պետք է կազմվեն ճշգրիտ աղբյուրից և ներառեն ֆիզիկական տողերի միջակայքերը, նպատակը, մուտքերը, ելքերը, կախվածությունները, կողմնակի ազդեցություններն ու անվտանգության հետևանքները։ Generated, minified, lock, binary և data ֆայլերում ռիսկային inline փոփոխություններ մի արեք։