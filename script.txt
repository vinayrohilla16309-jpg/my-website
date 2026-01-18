document.getElementById('clipForm').addEventListener('submit', function(event) {
    event.preventDefault();
    
    const url = document.getElementById('url').value;
    const quality = document.getElementById('quality').value;
    const length = parseInt(document.getElementById('length').value);
    
    // Extract video ID from URL
    const videoIdMatch = url.match(/(?:https?:\/\/)?(?:www\.)?youtube\.com\/watch\?v=([a-zA-Z0-9_-]+)/);
    if (!videoIdMatch) {
        alert('Invalid YouTube URL');
        return;
    }
    const videoId = videoIdMatch[1];
    
    // Clear previous clips
    const container = document.getElementById('clipsContainer');
    container.innerHTML = '';
    
    // Simulate AI: Generate 3-4 random start times (in seconds) for "popular scenes"
    const numClips = Math.floor(Math.random() * 2) + 3; // 3 or 4 clips
    const timestamps = [];
    for (let i = 0; i < numClips; i++) {
        timestamps.push(Math.floor(Math.random() * 600)); // Random start between 0-10min
    }
    
    // Generate embed iframes for each clip
    timestamps.forEach((start, index) => {
        const clipDiv = document.createElement('div');
        clipDiv.className = 'clip';
        
        // YouTube embed URL with start time and autoplay disabled
        const embedUrl = `https://www.youtube.com/embed/${videoId}?start=${start}&end=${start + length}&rel=0`;
        
        clipDiv.innerHTML = `
            <h3>Clip ${index + 1} (${length}s, ${quality})</h3>
            <iframe src="${embedUrl}" allowfullscreen></iframe>
            <p>Simulated popular scene starting at ${Math.floor(start / 60)}:${(start % 60).toString().padStart(2, '0')}</p>
        `;
        
        container.appendChild(clipDiv);
    });
});