Background

Summary
This section details the research and technical foundations supporting this project. Section 2.1 reviews published literature on Computational Thinking (CT) education, Cognitive Load Theory, Constructionism, and prior Maynooth University robotics research. Section 2.2 outlines the technical specifications of the hardware platforms (Sphero indi and Sphero BOLT) and how existing PACT and Bebras tasks are adapted around core CT concepts.

2.1 Topic material

Computational thinking is an essential problem-solving skill that enables learners to abstract, decompose, pattern-match, and structure algorithmic logic (Wing, 2006). However, introductory programming frequently presents high cognitive hurdles for novices when syntax and abstract execution rules are introduced too quickly (Kazimoglu et al., 2012). While educational robotics has been shown to boost engagement and provide immediate physical feedback in STEM learning, integrating robotics into formal classrooms requires clear, accessible pedagogical designs that teachers can adopt without extensive technical overhead (Bers et al., 2019; Ching & Hsu, 2023).

Learning to code requires managing multiple mental processes simultaneously. According to Cognitive Load Theory (Sweller, 1988; Chandler & Sweller, 1991), human working memory is strictly limited. When instructional tools create a split-attention effect—forcing a beginner to constantly shift attention between a screen interface and a physical robot—extraneous cognitive load increases. Introducing beginners to screen-free physical manipulatives before transitioning to screen-based block coding helps manage this cognitive demand.

Seymour Papert's theory of Constructionism (Papert, 1980) demonstrates that learners build stronger mental models when actively manipulating physical "objects to think with." Tangible color tiles and physical obstacles turn abstract program execution into visible, spatial cause-and-effect on the floor.

This project builds directly upon Maynooth University's PACT (Programming and Advanced Computational Thinking) initiative and tasks inspired by the Bebras Computational Thinking Challenge (Maynooth University, 2025). Specifically, it extends the prior Maynooth University FYP work of Martin (2026), who designed Sphero indi challenges across core CT pillars alongside a browser-based simulator and evaluated engagement and tool preferences across multiple age groups. While Martin (2026) focused on cross-age comparisons and longer multi-part sessions using Sphero indi, this project focuses on developing concise, ~10-minute single-topic activities and demonstrations by adapting existing PACT/Bebras challenges across both Sphero indi and Sphero BOLT for primary school classrooms and public outreach events.

2.2 Technical material

This section covers hardware specifications, platform mechanics, and how PACT and Bebras tasks map onto computational thinking concepts and each robot.

Hardware platforms

-Sphero indi: An entry level educational robot designed for screen-free CT instruction (Sphero, 2021). It uses an underbody optical color sensor to detect physical rubber or durable card tiles placed on the floor, where each color triggers a specific movement (e.g., Green = Go forward, Yellow = Slow down, Red = Stop, Blue/Pink = 90° turns, Purple = Spin). Learners construct physical algorithms spatially without needing a screen. Hands-on familiarisation and live pilot testing with Sphero indi were conducted during Science Night (November 13, 2026).
  
-Sphero BOLT: A programmable robotic sphere controlled via the Sphero Edu application on tablets or computers. Beginners program BOLT using a visual drag and drop block-coding interface (similar to Scratch), with support for text-based JavaScript and Python for older learners. BOLT also includes a programmable 8x8 LED matrix, ambient light sensor, infrared communication, accelerometer, and gyroscope, enabling visual feedback and sensor driven activities. Technical and interface research on Sphero BOLT has been initiated, with hands-on testing and task prototyping scheduled for the next development stage.

PACT / Bebras Task adaptation & CT categories

Following PACT resource design principles (Maynooth University, 2025; Martin, 2026), existing unplugged puzzles are adapted into concise, ~10-minute activities around core CT dimensions while matching each task to Sphero indi or Sphero BOLT:

-Algorithms & sequencing: Ordering step by step tiles (indi) or movement blocks (BOLT) to follow rules and constraints while reaching a target (e.g., Trail to the Pot of Gold).
-Abstraction & simplification: Filtering out unnecessary detours, turns, or steps to focus on the essential route or rule needed to reach a goal (e.g., The Elf's Shortest Route and Shortest Car Journey).
-Pattern recognition & iteration: Identifying and tracing repeating cycles or movement patterns using tile sequences (indi) or loop structures (BOLT).
-Decomposition & data representation: Breaking multi-step challenges into smaller sub-problems or representing information through physical layout choices and BOLT outputs such as its LED matrix.
References

Bers, M. U., González-González, C., & Armas-Torres, M. B. (2019). Coding as a playground: Promoting early childhood computational thinking on screen and off. Computers & Education, 138, 89-104.

Chandler, P., & Sweller, J. (1991). Cognitive load theory and the format of instruction. Cognition and Instruction, 8(4), 293-332.

Ching, Y. H., & Hsu, Y. C. (2023). Robotics in computational thinking education for young learners: A review of empirical research. Computers & Education, 194, 104688.

Kazimoglu, C., Kiernan, M., Bacon, L., & MacKinnon, L. (2012). Learning programming at the introductory level: An indicator-based approach to assessing computational thinking with video games. Computers & Education, 59(3), 980-999.

Martin, J. (2026). Computer programming Education: Lesson plans and demos using Sphero Indi robots. Final Year Project Thesis, Department of Computer Science, Maynooth University.

Maynooth University. (2025). PACT: Programming and Advanced Computational Thinking Portal. Department of Computer Science.

Papert, S. (1980). Mindstorms: Children, Computers, and Powerful Ideas. Basic Books, Inc.

Sphero. (2021). Sphero Indi Educator Guide Book. Sphero Inc.

Sweller, J. (1988). Cognitive load during problem solving: Effects on learning. Cognitive Science, 12(2), 257-285.

Wing, J. M. (2006). Computational thinking. Communications of the ACM, 49(3), 33-35.
