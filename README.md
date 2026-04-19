# Tracking

## 🧠 What is Tracking?
Tracking is a fundamental task in computer vision that aims to estimate the position of an object, a region, or a set of feature points over time in a video sequence. Instead of analyzing each frame independently, tracking exploits the temporal continuity of motion to follow a target across consecutive frames. The goal is to maintain a consistent estimate of the target location even in the presence of noise, appearance changes, or partial occlusions.  
Tracking is widely used in many real-world applications, including:
- Video surveillance
- Sports analytics
- Human motion analysis
- Autonomous driving
- Robotics and navigation

## 🧪 What are we going to see today?
- **Good Features to Track + Lucas-Kanade Optical Flow**: Detect salient points and track them across frames using optical flow.  
- **Kalman Filter**: Estimate the target state over time by combining motion prediction and noisy measurements.
- **Particle Filter**: Represent the target state with many hypotheses and update them probabilistically over time.  
