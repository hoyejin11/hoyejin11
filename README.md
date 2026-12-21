### 👋 Hi, I'm Yejin Ho

🎓 Physics undergraduate (CS minor) at Konkuk University, Seoul

I work on physics-grounded learning for mobile robots:
first model why a robot gets stuck, then let reinforcement learning adapt on top of that model.

- 🔭 I'm currently working on **rover-link**: hardware validation of a variable-length linked rover pair
- 🌱 I'm currently learning ROS 2, C++ and robot dynamics
- 🤖 I'm interested in unmanned ground and aerial vehicles, field robotics, and terrain-adaptive mobility
- 💬 Ask me about MuJoCo, PPO, and turning a physics model into a control rule
- 📫 How to reach me: hoyejin11@gmail.com
- ⚡ Fun fact: I study physics, but most of my time goes to rovers that get stuck

---

### 🚀 Projects

#### 🌕 [rover-link](https://github.com/hoyejin11/Rover-link)
Small rovers are light and cheap, but mobility is their bottleneck: on bumps as large as the rover itself, they stall, and more torque does not help. Joining two rovers with a variable-length link lets the pair cross terrain that stops a single one.

- 🧩 **Problem**: small size limits mobility. A single rover stalls on body-scale terrain no matter how hard the wheels push
- 🔗 **Idea**: connect two rovers and change the link length while driving, so geometry does the work instead of torque
- 📐 **Model**: a rigid-support model predicts the link lengths where the pair stalls (matches 91% of 462 MuJoCo runs)
- 🧠 **Learning**: a PPO policy using only onboard signals adjusts the link length and escapes stalls on unseen random terrain
- 🏆 KAI Award, 2026 Future Aerospace Conference (sole author)


https://github.com/user-attachments/assets/671b7bd5-e10f-4adc-94ad-2c47a5ab6cc5


  
#### 👶 [SmartGlide](https://github.com/hoyejin11/SmartGlide)
A stroller that brakes by itself on slopes, rough surfaces, hand release and obstacles. Design rule: *the AI requests, physics guarantees.*

- 🙋 **My part**: AI and software design in a team of 5 (Bootivation Hackathon, 2026)
- 📡 **Sensing**: two IMUs, grip pressure, ToF distance and wheel speed at 20 Hz, turned into 24 features over 1-second windows
- 🧠 **Learning**: Random Forest picks the situation, Isolation Forest catches patterns nobody labeled
- ⚖️ **Physics layer**: every braking request is capped by tip-over, friction-circle, wheel-lift and load-bias limits, so a wrong prediction cannot brake too hard
- 🧪 **Validation**: whole pipeline tested end to end with a simulated serial device (full sensor integration was not finished at the event)


#### 🚗 [Emergency-braking failure prediction](https://github.com/hoyejin11/ML_emergency-stop-prediction-pybullet)
Predicting that a scaled vehicle will fail to stop before it happens, then turning the prediction into an alert rule a person can read.

- 🙋 **My part**: team lead of 4. Scenario variables, preprocessing, loss design and alert thresholds (models were trained by teammates)
- 🌧️ **Data**: about 10,000 PyBullet braking episodes with varied surface friction, mass, speed and braking point
- ⏱️ **Loss design**: a time-aware loss that penalizes late predictions, BCE × (1 + λ·t/T)
- 📊 **Result**: Transformer reached 92.6% precision and 86.1% recall on 2,033 test runs
- 🔍 **Finding**: 96.8% of detected failures were already flagged at the start, which led to a two-stage alert (before driving, while driving)

---<img width="1562" height="979" alt="image" src="https://github.com/user-attachments/assets/910128b8-d7d0-4ade-85b6-4a2da3e90eb9" />


### 🛠️ Tools

`Python` `PyTorch` `MuJoCo` `PyBullet` `Stable-Baselines3` `scikit-learn` `Arduino`
