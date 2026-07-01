<script>
    import { FaceDetector, FilesetResolver } from "@mediapipe/tasks-vision";
    import { onMount } from "svelte";

    let canvas;
    let faceDetector;
    let ready = $state(false);

    // Load the AI model ONCE when the page opens
    onMount(async () => {
        const vision = await FilesetResolver.forVisionTasks(
            "https://cdn.jsdelivr.net/npm/@mediapipe/tasks-vision@latest/wasm"
        );
        faceDetector = await FaceDetector.createFromOptions(vision, {
            baseOptions: {
                modelAssetPath:
                    "https://storage.googleapis.com/mediapipe-models/face_detector/blaze_face_short_range/float16/1/blaze_face_short_range.tflite",
            },
            runningMode: "IMAGE",
        });
        console.log("-----------------------------------")
        ready = true;
        console.log(ready,"ready")
        return ready
    });

    function handleFile(event) {
        const file = event.target.files[0];
        if (!file || !faceDetector) return;

        const ctx = canvas.getContext("2d");
        const img = new Image();
        img.onload = () => {
            canvas.width = img.width;
            canvas.height = img.height;
            ctx.drawImage(img, 0, 0);              // paint the photo

            // 1. AI FINDS the faces  → list of boxes
            const result = faceDetector.detect(img);

            // 2. YOUR CODE ACTS → blur each box
            for (const det of result.detections) {
                const { originX: x, originY: y, width: w, height: h } = det.boundingBox;
                ctx.save();
                ctx.beginPath();
                ctx.rect(x, y, w, h);
                ctx.clip();                          // only affect inside the box
                ctx.filter = `blur(${Math.max(w, h) / 6}px)`;
                ctx.drawImage(img, x, y, w, h, x, y, w, h);  // redraw that area, blurred
                ctx.restore();
            }
        };
        img.src = URL.createObjectURL(file);
    }

    function download() {
        const link = document.createElement("a");
        link.download = "blurred.png";
        link.href = canvas.toDataURL("image/png");
        link.click();
    }
</script>

<h1>Photo Privacy Scrubber</h1>
<p>{ready ? "✅ Ready — pick a photo" : "⏳ Loading AI model…"}</p>

<input type="file" accept="image/*" on:change={handleFile} disabled={!ready} />

<br /><br />
<canvas bind:this={canvas} style="border: 1px solid #ccc; max-width: 100%;"></canvas>
<br /><br />
<button on:click={download}>⬇️ Download blurred photo</button>