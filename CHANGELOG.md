# Changelog

## 2.0.0 — Object Box AR

- Added browser-side COCO-SSD object detection after camera capture.
- Added confidence-scored 2D bounding boxes.
- Added normalized detection metadata.
- Added estimated 3D depth boxes in the Three.js viewer.
- Added Firebase Storage for captured images.
- Added Firestore persistence for detection metadata.
- Replaced the demo QR drawing with a real QR encoder.
- Added Firebase security rules.
- Added GitHub Pages deployment workflow.
- Added public-project documentation.

## Note

The 3D box is an estimated visualization derived from a 2D image detector. It is not a true measured 3D reconstruction.
