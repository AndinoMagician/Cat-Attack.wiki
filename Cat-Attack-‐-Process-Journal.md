# Welcome to the Cat-Attack wiki!

<img width="797" height="449" alt="CatAttackMainImage" src="https://github.com/user-attachments/assets/bc905736-1682-43ae-a203-caa4d4657b5c" />

## Concept Development

From the outset, I knew I wanted to create a small, responsive game that made use of the phone’s camera to feel interactive and playful. Augmented Reality (AR) was the first concept that came to mind. AR blends the real world with digital elements by using the phone’s camera to overlay virtual objects onto what the camera sees. Essentially, it allows players to see and interact with computer generated items as if they exist in the real world.

Several popular games already use AR in creative ways. Pokémon Go, for example, combines AR, GPS, and real-world exploration. When players open the app, the camera feed becomes the backdrop, and digital Pokémon appear within that space. Players can then “throw” Poké Balls at them to try and catch them.

![Pokemon](https://github.com/user-attachments/assets/a88e3220-cf61-4203-a5ca-f52b8c0ccc7c)

Another example is Monster Hunter Now, which similarly uses the camera to project monsters into real-world environments so players can battle them through the screen. While these games rely heavily on AR placement and tracking, others use the camera differently. Active Arcade, for instance, uses body tracking rather than object placement. The camera monitors the player’s movements, allowing them to interact with on screen elements by physically moving in front of it. This approach is reminiscent of the Xbox Kinect system, which tracked full body motion for gameplay.

## Early Ideas

My first idea for this project was an AR style game that would place a small race car on a surface, like a desk or the ground, that the player could control using touch inputs. It sounded fun and visually interesting, but also quite complex to implement within the available timeframe. I wasn’t confident it would run smoothly through GitHub Pages, since AR typically performs best in a dedicated app environment.

Next, I brainstormed a simpler use of the camera, something that still interacted with the real world but didn’t rely on full AR tracking. I thought about letting the player “blast” virtual objects at real people or items detected by the camera. That felt much more achievable within the time limit. I wanted it to be funny and light hearted, but not overly cute like flowers or hearts. That’s when I landed on the idea of launching cats. The player would fire cartoon cats at people in the camera view, and if a cat landed on a detected person, they’d score points.

## Technical Development

Technically, accessing the camera is fairly straightforward, but detecting people accurately might be a bigger challenge. I wasn’t sure how precise it would be in a mobile browser, but I was keen to test it.

I committed to the “Cat Attack” concept and began coding the game. To stay organised, I separated the HTML, JavaScript, and CSS files, which made debugging much easier. I’ve been combining my own code with AI-assisted snippets whenever I get stuck or need clarification on a concept.

The game is hosted on GitHub Pages. When opened on a phone, it requests camera access and displays a button that lets you throw a cat. Initially, the cat appeared as a simple square placeholder. The site originally defaulted to the front-facing camera, but after testing, I added a toggle button to switch between front and rear cameras. Eventually, I removed the toggle altogether and kept the rear camera as the default.

For person detection, I used TensorFlow, which identifies people in real time using the live camera feed. It works reasonably well, though not perfectly—the accuracy can be inconsistent, possibly because the model updates continuously as the video feed changes. I plan to explore alternative detection libraries to see if any offer smoother or faster results.

<img width="232" height="500" alt="CatAttackShoot" src="https://github.com/user-attachments/assets/54052cb4-873f-4a16-908e-641d8d6ba61e" />
<img width="232" height="500" alt="CatAttackHit" src="https://github.com/user-attachments/assets/e461e416-0047-4424-aaae-d20e96a19c01" />


For my pitch presentation, I used AI-generated art to visualise the concept. Ideally, I’d like to draw and animate the cat myself once the game’s functionality is more stable. At this stage, the game gives players nine cats to throw, and they earn points whenever a cat hits a detected target.

<img width="151" height="208" alt="CatLaunch" src="https://github.com/user-attachments/assets/fe8e2657-3e0e-4df2-9f0e-432fb98b3ccf" />


## Tracking, Gameplay Logic, and Responsiveness

The game is responsive in that it processes live image data from the phone’s camera to detect people in real time. This detection forms the foundation of the gameplay: cats are “thrown” toward the detected human shapes. At present, the tracking works by identifying the keypoints of the most visible person in the camera feed. The person’s detected position becomes the target coordinate for where the cat is launched. This functions a bit like an old Star Wars or Battlestar Galactica targeting system, where the player lines up their aim and fires when a target is in the centre of the screen.

Originally, the throwing was fully manual, the player tapped a button when a person was detected in the camera view. Players had a set number of cats to throw, and the game would calculate a final score once all cats had been used. Overall, the experience felt a bit flat. To make it feel more responsive, I decided to shift to an automatic system where the game continuously detects people and fires cats at regular intervals.

## Iteration and Debugging

This change raised several design questions:

How fast should the cats fire?

Should the same person be hit multiple times?

Could I introduce a cooldown so the game feels more balanced?

Once I implemented continuous firing, I introduced a 30-second timer for each round. The new goal was to hit as many people as possible within the time limit, which helped create a more complete and satisfying game loop.

While I referred to TensorFlow earlier, it’s more accurate to say I’m using TensorFlow.js—a JavaScript library that allows pre-trained machine learning models to run directly in the browser. This means all processing happens locally on the device, rather than in the cloud. Keeping everything local was essential to avoid latency and maintain responsiveness.

For person detection, I initially used MoveNet, a pose estimation model designed for real-time performance. MoveNet can identify up to 17 keypoints per person (such as the nose, eyes, shoulders, and elbows). I experimented with both MoveNet and BlazePose. BlazePose is intended to be more accurate but requires more loading and processing power. When I tried BlazePose, I couldn’t get it working correctly, so I reverted to MoveNet.

The game now detects people, shoots cats, and has a functioning timer. The remaining issues were:

The timer started automatically as soon as camera access was granted.

The detection area was slightly misaligned with real people.

The game couldn’t be replayed without refreshing the browser and reauthorising the camera.

I added a “Start” button so the timer only begins when pressed, giving the player control over when the game starts. This improved the flow significantly, but I realised I needed a countdown. I then added a “3, 2, 1, GO!” sequence. I also continued refining detection accuracy, though results still vary.

Here’s an example of the working code using keypoints:

const keypoints = bestPose.keypoints.filter(k => k.score > 0.5);
if (keypoints.length > 0) {
  const centerX = keypoints.reduce((a, b) => a + b.x, 0) / keypoints.length;
  const centerY = keypoints.reduce((a, b) => a + b.y, 0) / keypoints.length;
}


When I tried to refine it further by isolating only upper-body points for better accuracy, the detection broke again:

const upperBodyNames = ["nose", "left_eye", "right_eye", "left_shoulder", "right_shoulder"];
const upperBody = keypoints.filter(k => upperBodyNames.includes(k.name));


Despite multiple attempts, this version never worked consistently, so I reverted once again.

I added sound effects, a proper reset button, and replaced the placeholder square with my illustrated cat graphic. Initially, the final score appeared underneath the reset button and wasn’t visible. I discovered that both elements were positioned on the camera overlay layer. Once I moved the final score to the main HUD layer, everything displayed correctly.

<img width="300" height="600" alt="Cat" src="https://github.com/user-attachments/assets/f814a853-0b28-4ce0-8e3a-2b5fa2ec3e03" />

## Detection
While detection has been an issue from the start I finally have something close to what I want. The detection box now tracks around the head. To make this work better I have offset the box, added some smoothing to reduce the jerkiness of the box and rounded the corners for visual clarity. 

My dectection code now looks like this: 

  if (!detector) return requestAnimationFrame(detectLoop);

  const poses = await detector.estimatePoses(video);
  ctx.clearRect(0, 0, overlay.width, overlay.height);
  overlay.width = video.videoWidth;
  overlay.height = video.videoHeight;

  if (poses.length > 0) {
    for (let pose of poses) {
      let keypoints = pose.keypoints.filter(k => k.score > 0.5);
      if (keypoints.length === 0) continue;

      // Focus on upper body keypoints only
      const upperBodyParts = [
        'nose', 'left_eye', 'right_eye', 
        'left_ear', 'right_ear', 
        'left_shoulder', 'right_shoulder', 
        'left_elbow', 'right_elbow'
      ];
      const upperBody = keypoints.filter(k => upperBodyParts.includes(k.name));
      if (upperBody.length === 0) continue;

      let centerX = upperBody.reduce((a, b) => a + b.x, 0) / upperBody.length;
      let centerY = upperBody.reduce((a, b) => a + b.y, 0) / upperBody.length;

      // Smooth movement (exponential moving average)
      smoothX = smoothX + (centerX - smoothX) * smoothingFactor;
      smoothY = smoothY + (centerY - smoothY) * smoothingFactor;

      smoothY -= 20;

      // Draw rounded rectangle
      const size = 100;
      const radius = 15;
      const x = smoothX - size / 2;
      const y = smoothY - size / 2;

      ctx.strokeStyle = "red";
      ctx.lineWidth = 3;
      ctx.beginPath();
      if (ctx.roundRect) {
        ctx.roundRect(x, y, size, size, radius);
      } else {
        // Fallback for browsers that don’t support roundRect
        drawRoundedRect(ctx, x, y, size, size, radius);
      }
      ctx.stroke();

      if (gameRunning) {
        const now = Date.now();
        if (now - lastShotTime > cooldown) {
          shootCat(smoothX, smoothY - 100);
          lastShotTime = now;
        }
      }
    }
  }

  updateProjectiles();
  requestAnimationFrame(detectLoop);
}
  
## Reflection

The final product functions and successfully demonstrates the concept of a responsive technology project. The game detects people through the camera feed and reacts by launching virtual cats at them. Players can start a game, interact by moving in front of the camera, and receive feedback through the scoring system and sound effects.

The technical side turned out to be more complex than expected, especially balancing detection performance with engaging gameplay. The choice to use TensorFlow.js and MoveNet enabled real-time, on-device processing without a server connection, keeping latency low and responsiveness high. However, this also introduced limitations in detection reliability.

In terms of design, the project is responsive, the player doesn’t directly control the camera, but the system itself responds dynamically to live environmental input. The final version succeeds as a responsive technology prototype, one that interprets live visual data and reacts playfully to the real world.

In a future version, I’d like to improve detection accuracy, refine responsiveness, and experiment with more dynamic cat behaviour to enhance replayability and challenge. Even with its limitations, this project successfully showcases a working prototype of a context-aware, camera-based system that blends humour, interaction, and real-time technology.