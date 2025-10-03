**Review of Prior Work on Browser Artifacts, Cookies, and Cache**

Web browsers persist a significant amount of user activity through cookies, cache objects, and local storage. These artifacts can reveal hostnames, access times, and session behavior that are useful in investigations. Prior work spans standards documents, developer documentation, and forensic tools. The following review summarizes major sources and explains why each leaves room for a focused, timeline oriented analyzer for one browser context.

W3C and vendor documentation on web storage describe the standards and implementation guidance for browser storage, including IndexedDB and the Same Origin Policy. These documents define how storage is scoped, where permissions apply, and the general behavior developers can expect. This material is foundational, but it does not provide acquisition or forensic decoding methods for cookies and cache as found on disk during an investigation. Therefore, the standards are necessary background but do not satisfy practical forensic needs.

Chrome DevTools guidance on managing storage explains how developers view or clear local storage, cookies, and cache within a running browser. These instructions help identify artifact types and fields that exist at runtime. 

Autopsy modules and community plugins can read common browser artifacts, including cookie SQLite databases and cache structures, and display them in a case view. These capabilities are broad, but they are generalized across applications and often stop at field extraction. Investigators still need to export, normalize, and timeline results in a way that answers case questions quickly. Thus the tool support is useful but does not provide a simple, dedicated timeline report for cookies and cache from a single browser.

FTK and similar commercial suites include carving and parsing for browser artifacts, along with triage views. These suites cover many formats, but workflow customization and export logic for research or teaching environments can be heavy. License requirements and environment setup can also create friction for a small academic project. Therefore, while powerful, these tools do not offer a lightweight, reproducible pipeline that a student can tailor and document.

Prior academic work on browser storage forensics has emphasized IndexedDB and security properties such as the Same Origin Policy. These studies clarify where artifacts live and what risks exist when storage is misused. They rarely focus on cookie and cache timelines as a first class reporting goal, and they often mix several storage types at once. Consequently, they inform file locations and concepts but leave a gap for a focused cookie and cache timeline generator.

Open source scripts for cookie parsing show how to query common cookie databases like Cookies SQLite for Chrome based browsers and Cookies sqlite for Firefox. Many scripts extract rows but do not normalize timestamps, join with cache hits, or publish a clean HTML timeline that an investigator can hand off. Therefore, the scripts are a good starting point but do not deliver the complete timeline oriented output this project proposes.

Conclusion: Existing standards, developer docs, and forensic tools identify what artifacts exist and where they live, but they do not provide a narrow, reproducible pipeline that extracts cookies and cache from one browser profile, normalizes fields, and publishes a simple HTML timeline backed by a small database. The proposed work fills that gap by delivering a lightweight extractor and report tailored to a single desktop browser.

****Ref**erences**:****

W3C (World Wide Web Consortium). Indexed Database API (IndexedDB). Available: https://www.w3.org/TR/IndexedDB/
 (accessed February 10, 2025).

W3C (World Wide Web Consortium). Same Origin Policy. Available: https://www.w3.org/Security/wiki/Same_Origin_Policy
 (accessed February 10, 2025).

Google Chrome Developers. Inspect and Manage Storage, Databases, and Caches. Available: https://developers.google.com/web/tools/chrome-devtools/manage-data/local-storage
 (accessed February 10, 2025).

Carrier B. Autopsy Digital Forensics Platform Documentation. Sleuth Kit, 2024. Available: https://www.sleuthkit.org/autopsy/
 (accessed February 10, 2025).

AccessData. Forensic Toolkit (FTK) Product Documentation. AccessData Group, 2024. Available: https://accessdata.com/products-services/forensic-toolkit-ftk
 (accessed February 10, 2025).

Paligu F., Varol C. Browser Forensic Investigations of WhatsApp Web Utilizing IndexedDB Persistent Storage. Future Internet, 12(11), 184, 2020. doi:10.3390/fi12110184.