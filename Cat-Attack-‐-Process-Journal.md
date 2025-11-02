Welcome to the Cat-Attack wiki!

Right from the start, I knew I wanted to make use of the phone's camera and create a small, responsive game that felt interactive and playful. Augmented Reality (AR) was the first idea that came to mind. AR blends the real world with digital elements by using the phone's camrea to overlay virtual objects onto what the camera sees. Essentially, it allows players to see and interact with computer-generated items that appear as if they exist in the real world. 
Several popular games already use AR in creative ways. Pokemon Go, for example, combines AR, GPS and real world exploration. When players open the app, the camera feed becomes the backdrop, and digital Pokemon are placed within that space. Players can then "throw" Poke balls at them to try catch them. 

Another example is Monster Hunter Now, which similarly uses the camera to project monsters into real-world environments so players can battle them through the screen. While those games rely heavily on AR placement and tracking, others use the camera differently. Active Arcade, for instance, uses body tracking rather than object placement. The Camera monitors your movements, and you interact with on-screen elements by physically moving in front of the camera. This approach is like the old XBox kinect system, which tracked full body motion for gameplay. 

My first idea for this project was something along the same lines, an AR style game that would place a small race car on a surface, like a desk or the ground, that the player could control using touch inputs. It sounded fun and visually intersting, but also quite complex to implement within the timeframe. I wasn't confident it would run smoothly through GitHub pages since AR often performs best in dedicated app. 

Next, I brainstormed a simpler use of the camera, something that still interacted with the real world but didn't rely on full AR tracking. I thought about letting the player "blast" virtual objects at real people or objects detected by the camera. That felt much more achievable within the time limit. Then I had to decide what to launch. I wanted it to be funny an light hearted, but also not overly cute like flowers or hearts. That's when I landed on the idea of launching cats. The player would fire cartoon cats at people in the camera view, and if a cat landed on a personm they'd score points. 

Technically, accessing the camera is fairly straightforward, but detecting people accurately is a much bigger challenge. I'm not sure how precise it will be on a mobile browser, but it's something I'm keen to test. 


I’ve now committed to the cat launching idea and begun coding the game. To keep things organised, I’m separating the HTML, JavaScript, and CSS files, which makes debugging much easier. I’ve been mixing my own code with some AI-assisted snippets whenever I get stuck or need to clarify a concept.

The game is hosted on GitHub Pages. When you open it on your phone, it asks for camera access and displays a button that lets you throw a cat. The cat is currently just represented by a simple square placeholder. Initially, the site defaulted to using the front facing camera and didn’t allow switching. I added a toggle button to swap between front and rear cameras, but after testing, I realized there was no need for the front one, so it now defaults to the rear camera.

For person detection, I’m using TensorFlow, which can identify people in real time using the live camera feed. It works reasonably well, though it’s not perfect, the accuracy can be inconsistent, possibly because the model updates continuously as the video feed changes. I plan to explore alternative detection libraries to see if any offer smoother or faster results.

For the pitch presentation, I’ve used AI-generated art to visualize the concept. Ideally, I’d like to draw and animate the cat myself once the website’s functionality is stable. At the moment, the game gives players nine cats to throw, and they earn points whenever a cat hits a detected target. If they miss the target, they get no points. I expect the gameplay and scoring system to evolve as I keep iterating on the mechanics and visuals.

While the game is very limited, it is more interactive than responsive. So I am going to try a new approach. At present the game detects the person, once the person has the detection on them you fire a cat at them. If the cat hits, you score points. The game isn't really that fun and as I mentioned it felt more interactive than responsice. So my next iteration will have a timer for the game, maybe 30 seconds. The cat fires automatically at the detected person. It hits them and you score points. The aim is to hit as main people as possible within the time frame. There are a few issues I know I will face with this new iteration: how quick the cats fire? Do they keep firing at the same person? Can I make it so the same person can only be hit once? And will I use a cooldown method? 

Things to make/change
Timer - keep it around 30 seconds
Detection - My detection is a little off, see what else is available. 
Keep it only firing one cat at a time or only hit the same person once.

It's late at night so I can't really test the detection. I have a timer that countdowns from 30 then it shows your final score. Next issue the game doesn't reset. The only way you reset is to refresh the page. 

Just tested the detection and there's no real improvement. I change the detection from MoveNet to BlazePose as this is meant to be more stable and accurate, but I am not getting anything better. I'll keep experimenting with this. To fix the timer starting as you open the game I have added a simple start button. You press go and the timer starts. Once this has a little polish on it, it will be a lot better. 

I still have the square to represent the cat flying. I have just finished the drawing and will implement it soon.

<img width="600" height="1200" alt="Cat" src="https://github.com/user-attachments/assets/9dde8da6-dcb5-4a27-84a3-f62935e1fe65" />

async function detectLoop() {
  if (!gameRunning || detectionLoopRunning) return;
  detectionLoopRunning = true;

  overlay.width = video.videoWidth;
  overlay.height = video.videoHeight;

  const poses = await detector.estimatePoses(video);

  ctx.clearRect(0, 0, overlay.width, overlay.height);

  if (poses.length > 0) {
    // Sort by pose score to pick the most confident one
    poses.sort((a, b) => (b.score || 0) - (a.score || 0));
    const bestPose = poses[0];
    const keypoints = bestPose.keypoints.filter(k => k.score > 0.5);

    if (keypoints.length > 0) {
      const centerX = keypoints.reduce((a, b) => a + b.x, 0) / keypoints.length;
      const centerY = keypoints.reduce((a, b) => a + b.y, 0) / keypoints.length;

      // Draw detection box
      ctx.strokeStyle = "red";
      ctx.lineWidth = 3;
      ctx.strokeRect(centerX - 50, centerY - 50, 100, 100);

      // Shoot only if enough time has passed
      const now = Date.now();
      if (now - lastShotTime > cooldown) {
        shootCat(centerX, centerY);
        lastShotTime = now;
      }
    }
  }


