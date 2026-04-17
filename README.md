!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern Portfolio | Dark Theme</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Custom CSS for animations and effects */
        .hero-image {
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), url('https://images.unsplash.com/photo-1517694712202-14dd9538aa97?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80');
            background-size: cover;
            background-position: center;
        }
        
        .skill-bar {
            transition: width 1.5s ease-in-out;
        }
        
        .project-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        
        .nav-link {
            position: relative;
        }
        
        .nav-link::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: 0;
            left: 0;
            background-color: #3b82f6;
            transition: width 0.3s ease;
        }
        
        .nav-link:hover::after {
            width: 100%;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .animate-fade-in {
            animation: fadeIn 1s ease-out forwards;
        }
    </style>
</head>
<body class="bg-gray-900 text-gray-100 font-sans">
    <!-- Navigation -->
    <nav class="fixed w-full bg-gray-900 bg-opacity-90 z-50 shadow-lg">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <div class="flex-shrink-0 flex items-center">
                    <span class="text-blue-400 font-bold text-xl">PORTFOLIO</span>
                </div>
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-4">
                        <a href="#home" class="nav-link px-3 py-2 rounded-md text-sm font-medium text-gray-300 hover:text-white">Home</a>
                        <a href="#about" class="nav-link px-3 py-2 rounded-md text-sm font-medium text-gray-300 hover:text-white">About</a>
                        <a href="#skills" class="nav-link px-3 py-2 rounded-md text-sm font-medium text-gray-300 hover:text-white">Skills</a>
                        <a href="#projects" class="nav-link px-3 py-2 rounded-md text-sm font-medium text-gray-300 hover:text-white">Projects</a>
                        <a href="#contact" class="nav-link px-3 py-2 rounded-md text-sm font-medium text-gray-300 hover:text-white">Contact</a>
                    </div>
                </div>
                <div class="md:hidden">
                    <button id="mobile-menu-button" class="text-gray-300 hover:text-white focus:outline-none">
                        <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>
        
        <!-- Mobile menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-gray-800">
            <div class="px-2 pt-2 pb-3 space-y-1 sm:px-3">
                <a href="#home" class="block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700">Home</a>
                <a href="#about" class="block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700">About</a>
                <a href="#skills" class="block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700">Skills</a>
                <a href="#projects" class="block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700">Projects</a>
                <a href="#contact" class="block px-3 py-2 rounded-md text-base font-medium text-gray-300 hover:text-white hover:bg-gray-700">Contact</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero-image min-h-screen flex items-center justify-center pt-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center animate-fade-in">
            <h1 class="text-4xl md:text-6xl font-bold mb-6 text-white">Hi, I'm <span class="text-blue-400">Arnav</span></h1>
            <h2 class="text-2xl md:text-3xl font-semibold mb-8 text-gray-300">Full Stack Web Developer</h2>
            <p class="text-lg md:text-xl mb-10 max-w-3xl mx-auto text-gray-300">I build exceptional digital experiences that are fast, accessible, visually appealing, and responsive.</p>
            <div class="flex justify-center space-x-4">
                <a href="#projects" class="px-8 py-3 bg-blue-600 hover:bg-blue-700 text-white font-medium rounded-lg transition duration-300">View Work</a>
                <a href="#contact" class="px-8 py-3 bg-gray-800 hover:bg-gray-700 text-white font-medium rounded-lg border border-gray-600 transition duration-300">Contact Me</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 bg-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-white mb-4">About <span class="text-blue-400">Me</span></h2>
                <div class="w-20 h-1 bg-blue-500 mx-auto"></div>
            </div>
            
            <div class="flex flex-col md:flex-row items-center gap-12">
                <div class="md:w-1/3 flex justify-center">
                    <div class="relative">
                        <div class="w-64 h-64 rounded-full overflow-hidden border-4 border-blue-500 shadow-lg">
                            <img src="https://images.app.goo.gl/xDaJhwYUpTS7DT876" alt="Profile" class="w-full h-full object-cover">
                        </div>
                        <div class="absolute -bottom-3 -right-3 bg-gray-900 p-3 rounded-full shadow-lg">
                            <span class="text-blue-400 text-2xl">👋</span>
                        </div>
                    </div>
                </div>
                
                <div class="md:w-2/3">
                    <h3 class="text-2xl font-semibold text-white mb-6">Who am I?</h3>
                    <p class="text-gray-300 mb-6 leading-relaxed">
                        I'm a passionate Full Stack Developer and a third-year B.Tech student at Sharda University, driven by curiosity and a desire to build impactful digital experiences. I specialize in developing scalable web applications using modern technologies across the MERN stack (MongoDB, Express.js, React.js, Node.js), and I enjoy bridging the gap between front-end design and back-end functionality.
                    </p>
                    <p class="text-gray-300 mb-8 leading-relaxed">
                        Over the past few years, I have worked on a variety of academic and personal projects—from interactive websites to full-fledged applications—constantly learning and exploring new frameworks, tools, and best practices. I'm also comfortable working with databases, REST APIs, and version control systems like Git.I thrive in collaborative environments, value clean and maintainable code, and am always looking for opportunities to improve and grow as a developer. Whether its building a user-friendly interface or optimizing server-side logic, I aim to deliver solutions that are not just functional but also elegant.
                    </p>
                    <p class="text-gray-300 mb-6 leading-relaxed">
                        Let connect and build something amazing together!
                    </p>
                    
                    <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
                        <div class="flex items-center">
                            <span class="text-blue-400 mr-2"><i class="fas fa-user-tie"></i></span>
                            <span class="text-gray-300">Arnav</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-blue-400 mr-2"><i class="fas fa-envelope"></i></span>
                            <span class="text-gray-300">arnavaryav@gmail.com</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-blue-400 mr-2"><i class="fas fa-phone"></i></span>
                            <span class="text-gray-300">+91 9264103115</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-blue-400 mr-2"><i class="fas fa-map-marker-alt"></i></span>
                            <span class="text-gray-300">Patna, Bihar, IND</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-blue-400 mr-2"><i class="fas fa-graduation-cap"></i></span>
                            <span class="text-gray-300">Computer Science</span>
                        </div>
                        <div class="flex items-center">
                            <span class="text-blue-400 mr-2"><i class="fas fa-briefcase"></i></span>
                            <span class="text-gray-300">0+ Experience</span>
                        </div>
                    </div>
                    
                    <div class="mt-8">
                        <a href="#" class="px-6 py-3 bg-blue-600 hover:bg-blue-700 text-white font-medium rounded-lg inline-flex items-center transition duration-300">
                            <i class="fas fa-download mr-2"></i> Download CV
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="py-20 bg-gray-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-white mb-4">My <span class="text-yellow-400">Skills</span></h2>
                <div class="w-20 h-1 bg-blue-500 mx-auto"></div>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
                <div>
                    <h3 class="text-xl font-semibold text-white mb-6">Coding Skills</h3>
                    
                    <div class="space-y-6">
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">HTML/CSS/JavaScript</span>
                                <span class="text-blue-400">95%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 95%"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">Java</span>
                                <span class="text-blue-400">90%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 90%"></div>
                            </div>
                        </div>

                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">C/C++</span>
                                <span class="text-blue-400">90%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 85%"></div>
                            </div>
                        </div>

                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">Python</span>
                                <span class="text-blue-400">75%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 85%"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">React</span>
                                <span class="text-blue-400">85%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 85%"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">Node.js</span>
                                <span class="text-blue-400">80%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 80%"></div>
                            </div>
                        </div>
                    </div>
                </div>
                
                <div>
                    <h3 class="text-xl font-semibold text-white mb-6">Professional Skills</h3>
                    
                    <div class="space-y-6">
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">Communication</span>
                                <span class="text-blue-400">90%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 90%"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">Team Work</span>
                                <span class="text-blue-400">85%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 85%"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">Team Management</span>
                                <span class="text-blue-400">80%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 85%"></div>
                            </div>
                        </div>

                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">Project Management</span>
                                <span class="text-blue-400">80%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 80%"></div>
                            </div>
                        </div>

                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">Leadership</span>
                                <span class="text-blue-400">90%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 85%"></div>
                            </div>
                        </div>
                        
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-gray-300 font-medium">Creativity</span>
                                <span class="text-blue-400">95%</span>
                            </div>
                            <div class="w-full bg-gray-800 rounded-full h-2.5">
                                <div class="skill-bar bg-blue-600 h-2.5 rounded-full" style="width: 95%"></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="mt-16">
                <h3 class="text-xl font-semibold text-pink-500 mb-8 text-center">Technologies I Work With</h3>
                <div class="flex flex-wrap justify-center gap-6">
                    <div class="flex flex-col items-center p-4 bg-gray-800 rounded-lg w-24 hover:bg-gray-700 transition duration-300">
                        <i class="fab fa-html5 text-4xl text-orange-500 mb-2"></i>
                        <span class="text-gray-300 text-sm">HTML5</span>
                    </div>
                    <div class="flex flex-col items-center p-4 bg-gray-800 rounded-lg w-24 hover:bg-gray-700 transition duration-300">
                        <i class="fab fa-css3-alt text-4xl text-blue-400 mb-2"></i>
                        <span class="text-gray-300 text-sm">CSS3</span>
                    </div>
                    <div class="flex flex-col items-center p-4 bg-gray-800 rounded-lg w-24 hover:bg-gray-700 transition duration-300">
                        <i class="fab fa-js text-4xl text-yellow-400 mb-2"></i>
                        <span class="text-gray-300 text-sm">JavaScript</span>
                    </div>
                    <div class="flex flex-col items-center p-4 bg-gray-800 rounded-lg w-24 hover:bg-gray-700 transition duration-300">
                        <i class="fab fa-react text-4xl text-blue-500 mb-2"></i>
                        <span class="text-gray-300 text-sm">React</span>
                    </div>
                    <div class="flex flex-col items-center p-4 bg-gray-800 rounded-lg w-24 hover:bg-gray-700 transition duration-300">
                        <i class="fab fa-node-js text-4xl text-green-500 mb-2"></i>
                        <span class="text-gray-300 text-sm">Node.js</span>
                    </div>
                    <div class="flex flex-col items-center p-4 bg-gray-800 rounded-lg w-24 hover:bg-gray-700 transition duration-300">
                        <i class="fas fa-database text-4xl text-blue-300 mb-2"></i>
                        <span class="text-gray-300 text-sm">MongoDB</span>
                    </div>
                    <div class="flex flex-col items-center p-4 bg-gray-800 rounded-lg w-24 hover:bg-gray-700 transition duration-300">
                        <i class="fab fa-java text-4xl text-red-500 mb-2"></i>
                        <span class="text-gray-300 text-sm">Java</span>
                    </div>
                    <div class="flex flex-col items-center p-4 bg-gray-800 rounded-lg w-24 hover:bg-gray-700 transition duration-300">
                        <i class="fab fa-python text-4xl text-blue-400 mb-2"></i>
                        <span class="text-gray-300 text-sm">Python</span>
                    </div>
                    <div class="flex flex-col items-center p-4 bg-gray-800 rounded-lg w-24 hover:bg-gray-700 transition duration-300">
                        <i class="fas fa-copyright text-4xl text-blue-300 mb-2"></i>
                        <span class="text-gray-300 text-sm">C</span>
                    </div>
                    <div class="flex flex-col items-center p-4 bg-gray-800 rounded-lg w-24 hover:bg-gray-700 transition duration-300">
                        <i class="fas fa-code text-4xl text-blue-500 mb-2"></i>
                        <span class="text-gray-300 text-sm">C++</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="py-20 bg-gray-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-white mb-4">My <span class="text-green-400">Projects</span></h2>
                <div class="w-20 h-1 bg-blue-500 mx-auto"></div>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Project 1 -->
                <div class="project-card bg-gray-900 rounded-lg overflow-hidden shadow-lg transition duration-300">
                    <div class="h-48 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Project 1" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-white mb-2">Symptoms Based Medicine Recommender</h3>
                        <p class="text-gray-300 mb-4">A full-featured medicine recommender which recommends medicine according to the symptoms given by user at various levels.</p>
                        <div class="flex flex-wrap gap-2 mb-4">
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">Python</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">Node.js</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">HTML</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">CSS</span>
                        </div>
                        <div class="flex space-x-3">
                            <a href="#" class="text-blue-400 hover:text-blue-300"><i class="fas fa-external-link-alt"></i> Live Demo</a>
                            <a href="#" class="text-gray-400 hover:text-gray-300"><i class="fab fa-github"></i> Code</a>
                        </div>
                    </div>
                </div>
                
                <!-- Project 2 -->
                <div class="project-card bg-gray-900 rounded-lg overflow-hidden shadow-lg transition duration-300">
                    <div class="h-48 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1555421689-3f034debb7a6?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Project 2" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-white mb-2">Movie Ticket Booking System</h3>
                        <p class="text-gray-300 mb-4">A productivity application for managing booking of movies tickets by enhanced fixing of bugs in current app.</p>
                        <div class="flex flex-wrap gap-2 mb-4">
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">MySQL</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">JavaScript</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">CSS</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">HTML</span>
                        </div>
                        <div class="flex space-x-3">
                            <a href="#" class="text-blue-400 hover:text-blue-300"><i class="fas fa-external-link-alt"></i> Live Demo</a>
                            <a href="#" class="text-gray-400 hover:text-gray-300"><i class="fab fa-github"></i> Code</a>
                        </div>
                    </div>
                </div>
                
                <!-- Project 3 -->
                <div class="project-card bg-gray-900 rounded-lg overflow-hidden shadow-lg transition duration-300">
                    <div class="h-48 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Project 3" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-white mb-2">Online Attendance System</h3>
                        <p class="text-gray-300 mb-4">An online attendance system which is faster and reliable for both users and students.</p>
                        <div class="flex flex-wrap gap-2 mb-4">
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">CSS</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">Express</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">PostgreSQL</span>
                        </div>
                        <div class="flex space-x-3">
                            <a href="#" class="text-blue-400 hover:text-blue-300"><i class="fas fa-external-link-alt"></i> Live Demo</a>
                            <a href="#" class="text-gray-400 hover:text-gray-300"><i class="fab fa-github"></i> Code</a>
                        </div>
                    </div>
                </div>
                
                <!-- Project 4 -->
                <div class="project-card bg-gray-900 rounded-lg overflow-hidden shadow-lg transition duration-300">
                    <div class="h-48 overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1551434678-e076c223a692?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1470&q=80" alt="Project 4" class="w-full h-full object-cover">
                    </div>
                    <div class="p-6">
                        <h3 class="text-xl font-semibold text-white mb-2">Weather Application</h3>
                        <p class="text-gray-300 mb-4">Real-time weather forecasting application with location-based services and 5-day forecasts.</p>
                        <div class="flex flex-wrap gap-2 mb-4">
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">JavaScript</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">OpenWeather API</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">Geolocation API</span>
                            <span class="px-2 py-1 bg-blue-900 text-blue-300 text-xs rounded">CSS3</span>
                        </div>
                        <div class="flex space-x-3">
                            <a href="#" class="text-blue-400 hover:text-blue-300"><i class="fas fa-external-link-alt"></i> Live Demo</a>
                            <a href="#" class="text-gray-400 hover:text-gray-300"><i class="fab fa-github"></i> Code</a>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-12">
                <a href="#" class="px-8 py-3 bg-blue-600 hover:bg-blue-700 text-white font-medium rounded-lg inline-flex items-center transition duration-300">
                    <i class="fas fa-folder-open mr-2"></i> View All Projects
                </a>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 bg-gray-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-white mb-4">Get In <span class="text-blue-400">Touch</span></h2>
                <div class="w-20 h-1 bg-blue-500 mx-auto"></div>
            </div>
            
            <div class="flex flex-col lg:flex-row gap-12">
                <div class="lg:w-1/2">
                    <h3 class="text-2xl font-semibold text-white mb-6">Contact Information</h3>
                    <p class="text-gray-300 mb-8 leading-relaxed">
                        Feel free to reach out to me for any questions or opportunities. I'm always open to discussing new projects, creative ideas or opportunities to be part of your vision.
                    </p>
                    
                    <div class="space-y-6">
                        <div class="flex items-start">
                            <div class="flex-shrink-0 bg-blue-600 p-3 rounded-full">
                                <i class="fas fa-map-marker-alt text-white"></i>
                            </div>
                            <div class="ml-4">
                                <h4 class="text-lg font-medium text-white">Location</h4>
                                <p class="text-gray-300">Patna, Bihar, IND</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <div class="flex-shrink-0 bg-blue-600 p-3 rounded-full">
                                <i class="fas fa-envelope text-white"></i>
                            </div>
                            <div class="ml-4">
                                <h4 class="text-lg font-medium text-white">Email</h4>
                                <p class="text-gray-300">arnavaryav@gmail.com</p>
                            </div>
                        </div>
                        
                        <div class="flex items-start">
                            <div class="flex-shrink-0 bg-blue-600 p-3 rounded-full">
                                <i class="fas fa-phone-alt text-white"></i>
                            </div>
                            <div class="ml-4">
                                <h4 class="text-lg font-medium text-white">Phone</h4>
                                <p class="text-gray-300">+91 9264103115</p>
                            </div>
                        </div>
                    </div>
                    
                    <div class="mt-8">
                        <h4 class="text-lg font-medium text-white mb-4">Follow Me</h4>
                        <div class="flex space-x-4">
                            <a href="https://github.com/arnav082005" class="w-10 h-10 bg-gray-800 hover:bg-blue-600 rounded-full flex items-center justify-center transition duration-300">
                                <i class="fab fa-github text-white"></i>
                            </a>
                            <a href="https://www.linkedin.com/in/arnav-b41653355/$0" class="w-10 h-10 bg-gray-800 hover:bg-blue-600 rounded-full flex items-center justify-center transition duration-300">
                                <i class="fab fa-linkedin-in text-white"></i>
                            </a>
                            <a href="#" class="w-10 h-10 bg-gray-800 hover:bg-blue-600 rounded-full flex items-center justify-center transition duration-300">
                                <i class="fab fa-twitter text-white"></i>
                            </a>
                            <a href="https://www.instagram.com/arnavvv_08/$0" class="w-10 h-10 bg-gray-800 hover:bg-blue-600 rounded-full flex items-center justify-center transition duration-300">
                                <i class="fab fa-instagram text-white"></i>
                            </a>
                        </div>
                    </div>
                </div>
                
                <div class="lg:w-1/2">
                    <form class="space-y-6">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <div>
                                <label for="name" class="block text-sm font-medium text-gray-300 mb-1">Your Name</label>
                                <input type="text" id="name" class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-white placeholder-gray-400 transition duration-300" placeholder="John Doe">
                            </div>
                            <div>
                                <label for="email" class="block text-sm font-medium text-gray-300 mb-1">Your Email</label>
                                <input type="email" id="email" class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-white placeholder-gray-400 transition duration-300" placeholder="john@example.com">
                            </div>
                        </div>
                        <div>
                            <label for="subject" class="block text-sm font-medium text-gray-300 mb-1">Subject</label>
                            <input type="text" id="subject" class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-white placeholder-gray-400 transition duration-300" placeholder="Subject">
                        </div>
                        <div>
                            <label for="message" class="block text-sm font-medium text-gray-300 mb-1">Message</label>
                            <textarea id="message" rows="5" class="w-full px-4 py-3 bg-gray-800 border border-gray-700 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-white placeholder-gray-400 transition duration-300" placeholder="Your message here..."></textarea>
                        </div>
                        <div>
                            <button type="submit" class="w-full px-6 py-3 bg-blue-600 hover:bg-blue-700 text-white font-medium rounded-lg transition duration-300">
                                Send Message
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-800 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="mb-4 md:mb-0">
                    <span class="text-blue-400 font-bold text-xl">PORTFOLIO</span>
                </div>
                <div class="text-gray-300 text-sm">
                    © 2025 Arnav. All rights reserved.
                </div>
                <div class="flex space-x-4 mt-4 md:mt-0">
                    <a href="https://github.com/arnav082005" class="text-gray-300 hover:text-blue-400 transition duration-300">
                        <i class="fab fa-github"></i>
                    </a>
                    <a href="https://www.linkedin.com/in/arnav-b41653355/$0" class="text-gray-300 hover:text-blue-400 transition duration-300">
                        <i class="fab fa-linkedin-in"></i>
                    </a>
                    <a href="#" class="text-gray-300 hover:text-blue-400 transition duration-300">
                        <i class="fab fa-twitter"></i>
                    </a>
                    <a href="https://www.instagram.com/arnavvv_08/$0" class="text-gray-300 hover:text-blue-400 transition duration-300" target="_blank" rel="noopener noreferrer">
                        <i class="fab fa-instagram"></i>
                    </a>
                </div>
            </div>
        </div>
    </footer>

    <!-- Back to Top Button -->
    <button id="back-to-top" class="fixed bottom-8 right-8 bg-blue-600 hover:bg-blue-700 text-white p-3 rounded-full shadow-lg transition duration-300 opacity-0 invisible">
        <i class="fas fa-arrow-up"></i>
    </button>

    <script>
        // Mobile menu toggle
        const mobileMenuButton = document.getElementById('mobile-menu-button');
        const mobileMenu = document.getElementById('mobile-menu');
        
        mobileMenuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });
        
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 70,
                        behavior: 'smooth'
                    });
                    
                    // Close mobile menu if open
                    mobileMenu.classList.add('hidden');
                }
            });
        });
        
        // Back to top button
        const backToTopButton = document.getElementById('back-to-top');
        
        window.addEventListener('scroll', () => {
            if (window.pageYOffset > 300) {
                backToTopButton.classList.remove('opacity-0', 'invisible');
                backToTopButton.classList.add('opacity-100', 'visible');
            } else {
                backToTopButton.classList.remove('opacity-100', 'visible');
                backToTopButton.classList.add('opacity-0', 'invisible');
            }
        });
        
        backToTopButton.addEventListener('click', () => {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });
        
        // Animate skill bars when they come into view
        const skillBars = document.querySelectorAll('.skill-bar');
        
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    const width = entry.target.style.width;
                    entry.target.style.width = '0';
                    setTimeout(() => {
                        entry.target.style.width = width;
                    }, 100);
                }
            });
        }, { threshold: 0.5 });
        
        skillBars.forEach(bar => {
            observer.observe(bar);
        });
    </script>
</body>
</html>
