Welcome to the SportsmeetsAI wiki!

<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>Here’s a complete GitHub Wiki page draft for your project <strong>“Sports meets AI”</strong>, formatted in Markdown for easy upload:</p>
<hr />
<h1>🥋 Sports meets AI — Taekwondo Scoring &amp; Training System</h1>
<h2>📘 Overview</h2>
<p><strong>Sports meets AI</strong> is a computer vision–powered training and scoring system designed to evaluate taekwondo forms. By comparing student performance videos against instructor references, the system provides pose-based grading, feedback, and guidance. This democratizes martial arts training by enabling scalable, personalized coaching through AI. By uploading instructor videos (or referencing YouTube forms) and student practice videos, the system will detect poses, compare movement sequences, grade performance, and offer actionable feedback. The goal is to democratize martial arts training with real-time, explainable AI guidance. Well this is just the tip of the iceberg, the same can be extended for an array of Sports/ team based events etc and potentially be embedded with some sort of edge device to address latency /a Virtual reality and Robotics too.</p>
<hr />
<h2>👥 Team Information</h2>
<ul>
<li><strong>Team Number:</strong> Group 10</li>
<li><strong>Team Members:</strong>
<ul>
<li>Arunkumar Rajaganapathy <em>(Team Lead)</em></li>
<li>Sunil Prasath</li>
<li>Neha Pandey</li>
</ul>
</li>
<li><strong>GitHub Repository:</strong> <a href="https://github.com/arrunkumarrusd/SportsmeetsAI">https://github.com/arrunkumarrusd/SportsmeetsAI</a></li>
<li><strong>Cloud Services Used:</strong>
<ul>
<li>Google Drive (video uploads and dataset sharing)</li>
<li>Google Colab (model training and pose analysis)</li>
</ul>
</li>
</ul>
<hr />
<h2>🎯 Project Objectives</h2>
<ul>
<li>Detect and extract pose keypoints from instructor and student videos</li>
<li>Normalize and compare movement sequences using PCA and DTW</li>
<li>Score student performance based on pose accuracy and timing</li>
<li>Provide visual feedback and improvement tips</li>
<li>Enable subscription-based access via mobile app integration</li>
</ul>
<hr />
<h2>📁 Dataset Details</h2>
<ul>
<li><strong>Sources:</strong>
<ul>
<li>Instructor videos ([Youtube Sample dataset](https://www.youtube.com/watch?v=Ot-rBhiIUKs)) </li>
<li>Student uploads</li>
<li>Public datasets (e.g., [UCF101](https://www.crcv.ucf.edu/data/UCF101.php), Human3.6M)  </li>
</ul>
</li>
<li><strong>Format:</strong> MP4 videos + extracted pose keypoints (JSON/CSV)</li>
<li><strong>Size:</strong> ~5–10 GB</li>
<li><strong>Resolution:</strong> 640×480 or 1280×720</li>
<li><strong>Preprocessing:</strong> Cropping, stabilization, pose extraction via MediaPipe/OpenPose</li>
</ul>
<hr />
<h2>🔍 Task Description</h2>
<ul>
<li><p><strong>Why it matters:</strong><br />
Taekwondo training often lacks scalable feedback mechanisms. This system enables remote evaluation and guidance using AI, making martial arts more accessible.</p>
</li>
<li><p><strong>Data quality:</strong><br />
Videos are mostly raw, captured via mobile/webcam. Some may be cropped or stabilized. Pose keypoints are extracted automatically.</p>
</li>
<li><p><strong>Prior use:</strong><br />
Pose estimation and action recognition datasets have been widely used in research. Our taekwondo-specific subset is novel.</p>
</li>
<li><p><strong>Feature extraction plan:</strong></p>
<ul>
<li>MediaPipe Pose for 2D joint coordinates</li>
<li>PCA for rotation correction</li>
<li>DTW/Siamese networks for sequence comparison</li>
<li>Feedback generation based on joint deviation and timing</li>
</ul>
</li>
<li><p><strong>Bad data handling:</strong></p>
<ul>
<li>Filter low-confidence frames</li>
<li>Interpolate missing keypoints</li>
<li>Exclude occluded or poorly lit videos</li>
</ul>
</li>
</ul>
<hr />
<h2>🧑‍🔧 Team Responsibilities</h2>

Member | Role & Contributions
-- | --
Arunkumar Rajaganapathy 
Sunil Prasath 
Neha Pandey 


<hr />
<h2>🚀 Future Scope</h2>
<ul>
<li>Mobile app integration with CoreML or backend scoring</li>
<li>Real-time feedback overlay</li>
<li>Expansion to other sports (e.g., basketball, yoga, gymnastics)</li>
<li>Subscription model for premium features</li>
</ul>
<hr />
<!--EndFragment --></BODY></HTML>