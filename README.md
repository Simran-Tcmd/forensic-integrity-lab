# Forensic Integrity Lab

An interactive, single-page learning lab for **cryptographic hashing, forensic imaging and integrity verification of digital evidence**.

Everything runs in the browser. Hashes are computed live with the Web Crypto API, and files you hash never leave your computer.

## What's inside

| Section | What you can do |
|---|---|
| **Hash lab** | Type two inputs and watch the MD5, SHA-1, SHA-256 and SHA-512 values update live. A grid shows the avalanche effect: how many characters and bits changed. |
| **File verifier** | Drop any file to get its MD5, SHA-1 and SHA-256. Paste an expected hash and get an instant match or mismatch verdict. |
| **Imaging bench** | Drag a suspect drive, write blocker, workstation, destination drive and evidence bag around a bench. Cables connect automatically. Run an acquisition with or without the write blocker, tamper with the image, and re-verify it. Every hash shown is a real SHA-256 of a 1 MB simulated disk. |
| **Workflow challenge** | Drag eight acquisition steps into the correct order and check your answer. |
| **Tools directory** | 16 tools and references (FTK Imager, Guymager, dc3dd, dd, libewf, sha256sum, Get-FileHash, certutil, hashdeep, ssdeep, Arsenal Image Mounter, Autopsy, The Sleuth Kit, CAINE, NIST NSRL, NIST CFTT). Filter them by job or platform, search, read step-by-step usage, copy commands and open official links. |
| **My toolkit** | A floating panel you can drag anywhere. Pin tools to it, and copy your list as Markdown. It is saved in your browser. |
| **Algorithms** | A to-scale comparison of digest sizes, with the forensic status of each algorithm. |
| **Cheat sheet** | Copy-ready commands for Linux, macOS and Windows. |

## Run it locally

No build step and no dependencies are needed.

```bash
git clone https://github.com/<your-username>/forensic-integrity-lab.git
cd forensic-integrity-lab
# open index.html in a browser, or serve it:
python3 -m http.server 8000   # then visit http://localhost:8000
```

> SHA-1 and SHA-512 use the browser's Web Crypto API, which needs HTTPS or `localhost`. If you open the file directly and a browser blocks it, MD5 and SHA-256 still work through built-in fallbacks.

## Publish with GitHub Pages

1. Create a new repository on GitHub, for example `forensic-integrity-lab`.
2. Upload `index.html` and `README.md` to the root of the default branch.
3. Go to **Settings › Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
5. After a minute, the site is live at `https://<your-username>.github.io/forensic-integrity-lab/`.

## Accessibility

- The bench equipment can be moved with the arrow keys once focused.
- The workflow cards have up and down buttons as well as drag.
- The page respects the reduced-motion setting.

## Disclaimer

This is an educational resource. It does not replace your laboratory's validated procedures, tool testing or legal advice. Product names belong to their respective owners, and links point to each project's official page.
