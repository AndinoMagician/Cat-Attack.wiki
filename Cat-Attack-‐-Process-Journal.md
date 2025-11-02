# Welcome to the Cat-Attack wiki!

## Concept Development

Right from the start, I knew I wanted to make use of the phone’s camera to create a small, responsive game that felt interactive and playful. Augmented Reality (AR) was the first idea that came to mind. AR blends the real world with digital elements by using the phone’s camera to overlay virtual objects onto what the camera sees. Essentially, it allows players to see and interact with computer-generated items that appear as if they exist in the real world.

Several popular games already use AR in creative ways. Pokémon Go, for example, combines AR, GPS, and real-world exploration. When players open the app, the camera feed becomes the backdrop, and digital Pokémon are placed within that space. Players can then “throw” Poké Balls at them to try and catch them.

Another example is Monster Hunter Now, which similarly uses the camera to project monsters into real-world environments so players can battle them through the screen. While those games rely heavily on AR placement and tracking, others use the camera differently. Active Arcade, for instance, uses body tracking rather than object placement. The camera monitors the player’s movements, allowing them to interact with on-screen elements by physically moving in front of it. This approach is reminiscent of the old Xbox Kinect system, which tracked full-body motion for gameplay.

## Early Ideas and Refinement

My first idea for this project was something along similar lines—an AR-style game that would place a small race car on a surface, like a desk or the ground, that the player could control using touch inputs. It sounded fun and visually interesting, but also quite complex to implement within the available timeframe. I wasn’t confident it would run smoothly through GitHub Pages, since AR typically performs best in a dedicated app environment.

Next, I brainstormed a simpler use of the camera—something that still interacted with the real world but didn’t rely on full AR tracking. I thought about letting the player “blast” virtual objects at real people or items detected by the camera. That felt much more achievable within the time limit. I wanted it to be funny and light-hearted, but not overly cute like flowers or hearts. That’s when I landed on the idea of launching cats. The player would fire cartoon cats at people in the camera view, and if a cat landed on a detected person, they’d score points.

## Technical Development

Technically, accessing the camera is fairly straightforward, but detecting people accurately is a much bigger challenge. I wasn’t sure how precise it would be on a mobile browser, but I was keen to test it.

I committed to the “cat-launching” concept and began coding the game. To stay organised, I separated the HTML, JavaScript, and CSS files, which made debugging much easier. I’ve been mixing my own code with AI-assisted snippets whenever I get stuck or need clarification on a concept.

The game is hosted on GitHub Pages. When opened on a phone, it requests camera access and displays a button that lets you throw a cat. The cat initially appeared as a simple square placeholder. The site originally defaulted to the front-facing camera, but after testing, I added a toggle button to switch between front and rear cameras. Eventually, I removed the toggle altogether and kept the rear camera as the default.

For person detection, I used TensorFlow, which identifies people in real time using the live camera feed. It works reasonably well, though not perfectly—the accuracy can be inconsistent, possibly because the model updates continuously as the video feed changes. I plan to explore alternative detection libraries to see if any offer smoother or faster results.

For my pitch presentation, I used AI-generated art to visualise the concept. Ideally, I’d like to draw and animate the cat myself once the game’s functionality is more stable. At this stage, the game gives players nine cats to throw, and they earn points whenever a cat hits a detected target.

## Iteration and Responsiveness

While the game worked, it initially felt more interactive than responsive. I wanted the system itself to react more dynamically to the player’s environment. In my next iteration, I introduced a timer—30 seconds per game—and changed the mechanics so that cats automatically fired at detected people. The goal was to hit as many people as possible within the time limit.

This change raised several design questions:

How fast should the cats fire?

Should the same person be hit multiple times?

Could I introduce a cooldown so the game feels more balanced?

I implemented the timer and end screen, but the game didn’t initially reset properly—you had to refresh the page to play again. Later, I added a reset button to restart the session.

## Debugging and Testing

I tested different detection models, switching from MoveNet to BlazePose, which is supposed to be more stable and accurate. However, there was little improvement. I added a “Start” button so the timer only began when pressed, preventing the game from starting automatically on page load.

At one point, I tried to add a countdown before the game began. This simple addition broke the detection entirely—it stopped recognising people until I reverted to an earlier script. After experimenting with the order of functions, video feed handling, and initialisation timing, I returned to my original detection method.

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

## Final Adjustments

I added sound effects, a proper reset button, and replaced the placeholder square with my illustrated cat graphic. Initially, the final score appeared underneath the reset button and wasn’t visible. I discovered that both elements were positioned on the camera overlay layer. Once I moved the final score to the main HUD layer, everything aligned correctly.

## Reflection

The final product functions and demonstrates the concept of a responsive technology project. The game detects people through the camera feed and reacts by launching virtual cats at them. Players can start a game, interact through motion in front of the camera, and receive feedback via the scoring system and sound.

While the detection isn’t as precise as I’d like, the prototype successfully showcases the idea of a camera-based, environment-aware interactive experience. With tighter detection and smoother performance, the concept could evolve into a more polished and engaging mobile experience.
