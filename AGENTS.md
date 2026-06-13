# mondrAIn

**mondrAIn** is a desktop application for exploring and applying visual transformations to images. It is a creative tool: users load a picture, choose a transformation, and see the result immediately. The name evokes Mondrian’s geometric, color-driven art and the idea of reinterpreting an image through structure and palette rather than treating it as a fixed photograph.

This document describes the product vision and the mental model agents should use when working on mondrAIn. It is not an implementation plan.

---

## Vision

mondrAIn turns any image into a canvas for experimentation. The user’s workflow is simple: open an image, pick a transformation, preview the outcome, and optionally save or compare results. The application should feel responsive, direct, and focused on the image—not buried in menus or settings.

The core experience is **transformation as exploration**. Each effect is a distinct lens on the same source material. Users can try grayscale, ASCII rendering, color manipulation, or geometric flips without losing their original image or worrying about irreversible edits.

### Intended capabilities

These are the primary transformations mondrAIn is built around:

| Transformation | Purpose |
|----------------|---------|
| **Grayscale** | Reduce the image to luminance, emphasizing tone, contrast, and composition. |
| **ASCII** | Map pixel brightness to characters, producing a text-based representation of the image. |
| **Swap / shift colors** | Remap or rotate color channels (or otherwise alter the palette) to produce stylized or surreal variants. |
| **Flip / mirror** | Reflect the image horizontally, vertically, or both—purely geometric reorientation. |

Additional effects may be added over time, but every new transformation should fit the same model: operate on the loaded image as pixel data, produce a preview, and remain independent of other transformations.

### Design principles

- **Image-first UI.** The loaded image and its transformed preview are the center of the application. Controls should be easy to reach but never compete with the picture.
- **Non-destructive by default.** The original upload is always preserved in memory (or on disk as the user’s source file). Transformations produce views or exports; they do not overwrite the source unless the user explicitly saves a new file.
- **Immediate feedback.** Selecting or adjusting a transformation should update the preview without unnecessary delay or confirmation steps.
- **Desktop-native.** mondrAIn is a local desktop app: file pickers, keyboard shortcuts, and window layout should match platform expectations. Processing runs on the user’s machine; no cloud upload is required for core functionality.
- **Consistency across formats.** PNG, JPEG, BMP, GIF, WebP, and other common formats are all just ways to supply pixel data. The app behaves the same regardless of how the file arrived.

---

## General knowledge

Agents and contributors must treat the following as fixed truths about how mondrAIn works:

### Images are pixel grids

Whenever the user uploads an image, treat it as a **grid (matrix) of pixels**. Each cell holds color information (typically RGB or RGBA). Width and height define the grid dimensions; `(x, y)` indexes a pixel from top-left.

The **file format** (PNG, JPEG, etc.) and the **file name** are irrelevant to transformation logic. Decoding a file yields a pixel matrix; encoding saves a pixel matrix back to a file. All transformation algorithms read and write pixel grids, not file-specific structures.

### Transformations are independent of each other

**All transformations are applied to the original image.** If a user applies transformation A and then applies transformation B, those two results are **independent of each other**—neither is an input to the other.

Concretely:

- Transformation A always reads from the **original** pixel grid.
- Transformation B also reads from the **original** pixel grid, not from A’s output.
- Switching from A to B (or running both in sequence for comparison) never chains or accumulates effects unless the product explicitly adds a separate “pipeline” or “stacked edits” feature in the future.

This model keeps behavior predictable: every effect is a fresh interpretation of the same source, and users can compare outcomes without untangling order-dependent state.

---

## What this document is not

- **Not a feature specification.** Parameter names, UI layout, algorithms, and file formats for export are out of scope here.
- **Not an implementation roadmap.** Phases, libraries, and architecture choices are left to separate planning.
- **Not a testing or coding standards guide.** Those belong in other project docs as the codebase grows.

When implementing mondrAIn, use this file to align with the product vision and the pixel-grid, independent-transformation model above.
