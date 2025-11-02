# Welcome to the Cat-Attack wiki!

## Concept Development

Right from the start, I knew I wanted to make use of the phone’s camera to create a small, responsive game that felt interactive and playful. Augmented Reality (AR) was the first idea that came to mind. AR blends the real world with digital elements by using the phone’s camera to overlay virtual objects onto what the camera sees. Essentially, it allows players to see and interact with computer-generated items that appear as if they exist in the real world.

Several popular games already use AR in creative ways. Pokémon Go, for example, combines AR, GPS, and real-world exploration. When players open the app, the camera feed becomes the backdrop, and digital Pokémon are placed within that space. Players can then “throw” Poké Balls at them to try and catch them.

Another example is Monster Hunter Now, which similarly uses the camera to project monsters into real-world environments so players can battle them through the screen. While those games rely heavily on AR placement and tracking, others use the camera differently. Active Arcade, for instance, uses body tracking rather than object placement. The camera monitors the player’s movements, allowing them to interact with on-screen elements by physically moving in front of it. This approach is reminiscent of the old Xbox Kinect system, which tracked full body motion for gameplay.

## Early Ideas

My first idea for this project was an AR style game that would place a small race car on a surface, like a desk or the ground, that the player could control using touch inputs. It sounded fun and visually interesting, but also quite complex to implement within the available timeframe. I wasn’t confident it would run smoothly through GitHub Pages, since AR typically performs best in a dedicated app environment.

Next, I brainstormed a simpler use of the camera, something that still interacted with the real world but didn’t rely on full AR tracking. I thought about letting the player “blast” virtual objects at real people or items detected by the camera. That felt much more achievable within the time limit. I wanted it to be funny and light-hearted, but not overly cute like flowers or hearts. That’s when I landed on the idea of launching cats. The player would fire cartoon cats at people in the camera view, and if a cat landed on a detected person, they’d score points.

## Technical Development

Technically, accessing the camera is fairly straightforward, but detecting people accurately is a much bigger challenge. I wasn’t sure how precise it would be on a mobile browser, but I was keen to test it.

I committed to the “cat attack” concept and began coding the game. To stay organised, I separated the HTML, JavaScript, and CSS files, which made debugging much easier. I’ve been mixing my own code with AI assisted snippets whenever I get stuck or need clarification on a concept.

The game is hosted on GitHub Pages. When opened on a phone, it requests camera access and displays a button that lets you throw a cat. The cat initially appeared as a simple square placeholder. The site originally defaulted to the front facing camera, but after testing, I added a toggle button to switch between front and rear cameras. Eventually, I removed the toggle altogether and kept the rear camera as the default.

For person detection, I used TensorFlow, which identifies people in real time using the live camera feed. It works reasonably well, though not perfectly, the accuracy can be inconsistent, possibly because the model updates continuously as the video feed changes. I plan to explore alternative detection libraries to see if any offer smoother or faster results.

For my pitch presentation, I used AI generated art to visualise the concept. Ideally, I’d like to draw and animate the cat myself once the game’s functionality is more stable. At this stage, the game gives players nine cats to throw, and they earn points whenever a cat hits a detected target.

## Tracking, Gameplay Logic, and Responsiveness

The game is responsive in that it processes live image data from the phone’s camera to detect people in real time. The detection forms the foundation of the gameplay, cats are “thrown” toward the detected human shapes. At present, the tracking works by identifying the keypoints of the most visible person in the camera feed. The person’s detected position (roughly the centre of their bounding box) becomes the target coordinate for where the cat is launched. This functions a bit like an old Star Wars or Battlestar Galactica targeting system, where the player lines up their aim and fires when a target is in the centre of the screen.

Originally, the throwing was fully manual, the player taps a button when a person is detected in the camera view. To make it feel more responsive, I shifted to an automatic system where the game continuously detects people and fires cats at regular intervals. They are scored for the amount of people they hit. The game now reacts to movement in the environment rather than relying entirely on the player’s timing.

Machine Learning Model and Technical Details

While I referred to TensorFlow earlier, it’s more accurate to say that I’m using TensorFlow.js — a JavaScript library that allows pre-trained machine learning models to run directly in the browser. This means all processing happens locally on the device, rather than in the cloud. Keeping everything client-side was essential to avoid latency, which would otherwise make the game feel delayed or disconnected from the player’s actions.

For person detection, I initially used MoveNet, a lightweight pose estimation model designed for real time. MoveNet can detect up to six people simultaneously and outputs 17 keypoints per person (such as nose, eyes, shoulders, elbows, etc.). I experimented with both MoveNet Lightning and MoveNet Thunder — Lightning provides faster results but slightly less accuracy, while Thunder gives smoother detection at the cost of frame rate.

Later, I tried BlazePose, another pose estimation model known for its stability and full-body tracking accuracy. However, BlazePose was noticeably slower in the browser, and sometimes failed to initialise depending on the user’s device and lighting conditions. I also explored Coco SSD and BodyPix, which detect full-body silhouettes rather than joints, but these added extra lag and inconsistent bounding boxes when multiple people appeared.

Ultimately, I stayed with MoveNet because it offered the best balance between detection accuracy and speed. Since the model runs directly on the phone using WebGL acceleration, latency is minimal — typically under 100ms on mid-to-high-end devices. That responsiveness is critical for maintaining the illusion of “real-time” interaction between the physical and virtual elements.

The game’s code continuously reads frames from the live video stream, processes them through the model to find keypoints, and uses the averaged positions to determine the target location for each thrown cat. Because all of this happens in-browser, the entire feedback loop — from detection to action — stays local and immediate.

GitHub Repository:
[https://github.com/your-username/cat-attack](https://github.com/AndinoMagician/Cat-Attack/wiki/Cat-Attack-%E2%80%90-Process-Journal/_edit#)
 (replace with your live link)

Hosting on GitHub Pages allowed for quick iteration and easy testing directly on mobile devices, which was important for debugging camera permissions, orientation, and rendering issues across different phones.

Iteration and Debugging

While the game worked, it initially felt more interactive than responsive. I wanted the system itself to react more dynamically to the player’s environment. In my next iteration, I introduced a timer — 30 seconds per game — and changed the mechanics so that cats automatically fired at detected people. The goal was to hit as many people as possible within the time limit.

This change raised several design questions:

How fast should the cats fire?

Should the same person be hit multiple times?

Could I introduce a cooldown so the game feels more balanced?

I implemented the timer and end screen, but the game didn’t initially reset properly — you had to refresh the page to play again. Later, I added a reset button to restart the session.

I tested different detection models, switching from MoveNet to BlazePose, which was meant to be more stable and accurate. However, there was little improvement. I added a “Start” button so the timer only began when pressed, preventing the game from starting automatically on page load.

At one point, I tried to add a countdown before the game began. This simple addition broke the detection entirely — it stopped recognising people until I reverted to an earlier script. After experimenting with the order of functions, video feed handling, and initialisation timing, I returned to my original detection method.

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

I added sound effects, a proper reset button, and replaced the placeholder square with my illustrated cat graphic. Initially, the final score appeared underneath the reset button and wasn’t visible. I discovered that both elements were positioned on the camera overlay layer. Once I moved the final score to the main HUD layer, everything aligned correctly.

Reflection

The final product functions and demonstrates the concept of a responsive technology project. The game detects people through the camera feed and reacts by launching virtual cats at them. Players can start a game, interact through movement in front of the camera, and receive feedback via the scoring system and sound.

The technical side ended up being more complex than expected — especially balancing detection performance with engaging gameplay. The choice to use TensorFlow.js and MoveNet allowed for real-time, on-device processing without the need for a server connection, keeping latency low and maintaining responsiveness. However, this also introduced limitations in detection reliability and the complexity of interactions.

In terms of design, the project sits between interactivity and responsiveness: the player doesn’t control the camera directly, but the system itself responds to live environmental input. The final version succeeds in demonstrating a responsive technology prototype — one that interprets live visual data and reacts playfully to the real world.

In a future version, I’d like to improve detection accuracy, refine the responsiveness, and experiment with more dynamic cat behaviour to enhance replayability and challenge. Even with its limitations, this project successfully showcases a working prototype of a context-aware, camera-based system that blends humour, interaction, and real-time technology.