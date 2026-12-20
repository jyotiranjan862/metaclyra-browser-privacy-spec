MetaClyra Backlink & Distribution Kit (First 20+ Referring Domains)

Current Status: Your Product Hunt launch (#1341506 — MetaClyra, launched 2026-12-04) is already live with the older tagline "Free AI Image Metadata & EXIF Remover". Now that MetaClyra has 101 live URLs (Image + PDF + C2PA + 300 DPI + Exam Name/Date), use this kit to build 15–30 real referring domains in the next 7–14 days.

Target 1: Directories & Product Listings (DR 70–90 DoFollow/Citation Links)
1. AlternativeTo (alternativeto.net)
Product Name: MetaClyra
URL: https://www.metaclyra.in
Platform: Web (Free / Zero Upload / Client-Side)
Tagline: 100% browser-RAM Image, PDF & C2PA Privacy Suite — zero server uploads.
Description:

MetaClyra is a free, zero-upload browser suite for Images, PDFs, and AI metadata privacy. Every tool runs locally in HTML5 ArrayBuffer, Canvas, and Web Worker RAM—nothing is ever uploaded to servers. Includes 14-layer PDF C2PA/EXIF scrubbing, batch Image/PDF MB-to-KB compression (20KB–500KB), interactive drag-crop Image Resizer (DS-160, UPSC, SSC, NEET), lossless 300 DPI header rewriting, Passport Name & Date stamping, WebP/PNG/JPG/AVIF conversion, Merge PDF, Split PDF, and PDF to JPG/PNG.

List as Alternative to: iLovePDF, iLoveIMG, TinyPNG, Pi7 Image Tool, IMResizer, Metadata2Go, ExifTool
2. SaaSHub (saashub.com), Toolify, There's An AI For That, Uneed, MicroLaunch
Short Pitch (under 160 chars):

Free 100% browser-RAM Image & PDF tools: strip C2PA/EXIF/GPS, compress MB to KB, set 300 DPI, and merge/split PDFs with zero server uploads.

Key Features Bullets:
Lossless binary EXIF, GPS, IPTC, C2PA & ComfyUI prompt removal (JPEG, PNG, WebP, 14-layer PDF)
Exact target-KB compression (20 KB, 50 KB, 100 KB, 200 KB, 500 KB) for Images & PDFs
Interactive drag-crop resizer + 300 DPI lossless header setter + Passport Name & Date maker
Merge PDF, Split PDF, PDF to JPG/PNG, and batch WebP/PNG/JPG/AVIF converter
Target 2: GitHub Open-Source Companion Repo (Developer Backlinks + AI Citations)

Create a public repo named metaclyra-metadata-spec or zero-upload-c2pa-exif-inspector on GitHub with this README.md (linking back to https://www.metaclyra.in):

markdown
MetaClyra — Browser-RAM Binary Metadata, C2PA & PDF Privacy Architecture

Reference notes and container byte-layout maps powering MetaClyra — a 100% client-side Image, PDF, and Metadata privacy suite running strictly inside browser ArrayBuffer, Canvas, and Web Worker memory (zero server uploads).

What Runs Locally in Browser RAM
AI & Metadata Privacy: AI & C2PA Metadata Remover · PDF C2PA Remover · PDF EXIF & GPS Remover · ComfyUI Workflow Remover
Image Size, DPI & Format: Image Compressor (20KB–200KB) · 300 DPI Converter · WebP / PNG / AVIF to JPG · Passport Name & Date
PDF Suite: Merge PDF · Split PDF · PDF Compressor · PDF to JPG / PNG
Binary Container Reference
Container	Inspected / Stripped Segments
JPEG	APP1 (EXIF/GPS/XMP), APP11 (C2PA JUMBF), APP13 (IPTC), COM
PNG	tEXt, zTXt, iTXt (Stable Diffusion / ComfyUI JSON), eXIf, c2pa, tIME
WebP	RIFF EXIF & XMP chunks + VP8X feature flag bits
PDF	Info dict (standard + custom), Catalog/Object /Metadata XMP, C2PA /AF + /EmbeddedFiles + JUMBF, /PieceInfo, /Annots, /OpenAction JS, and embedded /DCTDecode JPEG EXIF/GPS/C2PA
Target 3: Technical Article on Dev.to + Hashnode + Medium (Canonical Backlinks)
Title: How I Built a 14-Layer PDF C2PA & Image EXIF Remover in 100% Browser RAM (Zero Uploads)
Canonical URL: (leave blank or set to Dev.to; include 2–3 contextual links to https://www.metaclyra.in/pdf-c2pa-remover, https://www.metaclyra.in/ai-prompt-remover, and https://www.metaclyra.in/change-image-dpi)
Outline (Ready to Publish):
The Problem: Why deleting /Metadata in pdf-lib alone leaves orphaned XMP/C2PA streams in the saved PDF binary, and why cloud PDF/exam tools upload sensitive IDs to remote servers.
How Binary Surgery Works in Browser RAM:
JPEG marker scanning (APP1, APP11 JUMBF, APP13) without re-encoding SOS entropy pixels.
PNG chunk filtering (tEXt, iTXt, eXIf, c2pa) + pHYs CRC32 300 DPI header patching.
PDF 14-layer scrubbing (pdfDoc.context.delete(ref) for Catalog/Page/XObject /Metadata, /AF, /Names/EmbeddedFiles, plus surgical embedded /DCTDecode JPEG scrubbing).
Live Demo Links: Link directly to MetaClyra’s free tools (https://www.metaclyra.in/pdf-c2pa-remover, https://www.metaclyra.in/change-image-dpi, https://www.metaclyra.in/merge-pdf) and invite developers to verify 0 network payload in Chrome DevTools → Network.
Target 4: Community Posts (Reddit, Hacker News Show HN, Quora)
Hacker News (Show HN) / r/privacy / r/SideProject:
Title: Show HN: MetaClyra – Zero-upload browser-RAM suite for PDF C2PA/EXIF scrubbing, 300 DPI & KB tools
Body: Focus strictly on the privacy engineering: open Chrome DevTools → Network tab, drop a PDF or passport photo, verify 0 upload requests, and inspect the before/after metadata diff.
r/StableDiffusion / r/ComfyUI:
Share a quick breakdown of how PNG iTXt workflow JSON + APP11 C2PA manifests get picked up by social platforms, and link https://www.metaclyra.in/comfyui-workflow-remover.
r/UPSC / r/ssc / r/JEENEETards / Quora:
Answer questions from students struggling with "photo rejected not 300 DPI" or "how to add name and date under 50KB safely" linking https://www.metaclyra.in/add-name-date-on-photo and https://www.metaclyra.in/change-image-dpi.
