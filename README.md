<html>
<head>
  <title>CodeMaster Academy Dashboard</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f4f6f9;
    }

    header {
      background: #1e2a38;
      color: white;
      padding: 15px;
      text-align: center;
    }

    .container {
      padding: 20px;
    }

    .courses {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
      gap: 15px;
    }

    .card {
      background: white;
      border-radius: 10px;
      padding: 15px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    .progress-bar {
      background: #ddd;
      border-radius: 5px;
      overflow: hidden;
      height: 10px;
      margin-top: 10px;
    }

    .progress {
      height: 100%;
      background: #4caf50;
    }

    .deadlines {
      margin-top: 20px;
    }

    .video-section {
      margin-top: 30px;
    }

    video {
      width: 100%;
      border-radius: 10px;
    }

    .track-list button {
      margin: 5px;
      padding: 5px 10px;
      cursor: pointer;
    }
  </style>
</head>
<body>

<header>
  <h1>CodeMaster Academy </h1>
<p>Student Dashboard</p>
</header>

<div class="container">

  <h2>Enrolled Courses</h2>
  <div class="courses" id="courseContainer"></div>

  <div class="deadlines">
    <h2>Upcoming Deadlines</h2>
    <ul id="deadlineList"></ul>
  </div>

  <div class="video-section">
    <h2>Video </h2>
    <video id="videoPlayer" controls>
      <source id="videoSource" src="" type="video/mp4">
      Your browser does not support video.
    </video>

    <div class="track-list" id="trackList"></div>
  </div>

</div>

<script>
const API = {
  courses: "/api/courses",
  deadlines: "/api/deadlines",
  lectures: "/api/lectures"
};

const mockData = {
  courses: [
    { id: 1, title: "HTML", progress: 70 },
    { id: 2, title: "JavaScript Basics", progress: 40 },
    { id: 3, title: "Python Programming", progress: 85 }
  ],
  deadlines: [
    { course: "HTML", due: "10 April" },
    { course: "JavaScript Basics", due: "12 April" },
    { course: "Python Programming", due: "15 April" }
  ],
  lectures: [
    { title: "Intro to JS", url: "video1.mp4" },
    { title: "Functions in JS", url: "video2.mp4" }
  ]
};
function fetchAPI(endpoint) {
  return new Promise(resolve => {
    setTimeout(() => resolve(mockData[endpoint]), 500);
  });
}


fetchAPI("courses").then(data => {
  const container = document.getElementById("courseContainer");

  data.forEach(course => {
    const card = document.createElement("div");
    card.className = "card";

    card.innerHTML = `
      <h3>${course.title}</h3>
      <p>Progress: ${course.progress}%</p>
      <div class="progress-bar">
        <div class="progress" style="width:${course.progress}%"></div>
      </div>
    `;

    container.appendChild(card);
  });
});
fetchAPI("deadlines").then(data => {
  const list = document.getElementById("deadlineList");

  data.forEach(item => {
    const li = document.createElement("li");
    li.textContent = `${item.course} - Due: ${item.due}`;
    list.appendChild(li);
  });
});


fetchAPI("lectures").then(data => {
  const video = document.getElementById("videoPlayer");
  const source = document.getElementById("videoSource");
  const trackList = document.getElementById("trackList");

  
  source.src = data[0].url;
  video.load();

  data.forEach(lecture => {
    const btn = document.createElement("button");
    btn.textContent = lecture.title;

    btn.onclick = () => {
      source.src = lecture.url;
      video.load();
      video.play();
    };

    trackList.appendChild(btn);
  });
});
</script>

</body>
</html>
