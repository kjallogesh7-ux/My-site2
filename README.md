<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>EchoMist</title>
  <style>
    body { margin:0; font-family:Poppins,sans-serif; background:#121212; color:#fff;}
    .sidebar {width:220px; background:#1E1E1E; height:100vh; position:fixed; display:flex; flex-direction:column; padding-top:20px;}
    .sidebar a {padding:15px 20px; margin:5px 0; border-radius:5px; transition:0.3s; color:#fff; text-decoration:none;}
    .sidebar a:hover, .sidebar a.active {background:#FF6F00; color:#121212;}
    .main {margin-left:220px; padding:20px;}
    .card {background:#1E1E1E; border-radius:10px; overflow:hidden; margin:10px; cursor:pointer; display:inline-block; width:180px; text-align:center; transition:0.2s;}
    .card:hover {transform:scale(1.05);}
    .card img {width:100%; height:180px; object-fit:cover;}
    .player {position:fixed; bottom:0; left:220px; right:0; background:#181818; display:flex; align-items:center; justify-content:space-between; padding:10px 20px;}
    .player button {background:none; border:none; color:#FF6F00; font-size:20px; cursor:pointer;}
    h2 {margin-top:0;}
  </style>
</head>
<body>
  <div class="sidebar">
    <h2 style="color:#FF6F00;text-align:center;">EchoMist</h2>
    <a href="#" class="active">Home</a>
    <a href="#">Search</a>
    <a href="#">Your Library</a>
    <a href="#">+ Create Playlist</a>
  </div>
  <div class="main">
    <h2>Trending Songs</h2>
    <div id="songs"></div>
  </div>
  <div class="player">
    <div id="song-info">
      <strong id="song-title"></strong> - <span id="song-artist"></span>
    </div>
    <div>
      <button id="prev">&#9664;</button>
      <button id="play">&#9654;</button>
      <button id="next">&#9654;&#9654;</button>
      <audio id="audio"></audio>
    </div>
  </div>

  <script>
    const songs = [
      { title: "Lost in the Night", artist: "Nightfall", cover: "https://picsum.photos/200?random=1", url: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" },
      { title: "Urban Beats", artist: "City Vibes", cover: "https://picsum.photos/200?random=2", url: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3" },
      { title: "Chill Vibes", artist: "Relax Studio", cover: "https://picsum.photos/200?random=3", url: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3" }
    ];

    const songsDiv = document.getElementById('songs');
    const audio = document.getElementById('audio');
    const titleEl = document.getElementById('song-title');
    const artistEl = document.getElementById('song-artist');
    const playBtn = document.getElementById('play');
    let currentIndex = 0;
    let isPlaying = false;

    // Display song cards
    songs.forEach((song, idx) => {
      const card = document.createElement('div');
      card.className = 'card';
      card.innerHTML = '<img src="'+song.cover+'" /><h4>'+song.title+'</h4><p style="color:#B3B3B3">'+song.artist+'</p>';
      card.onclick = () => playSong(idx);
      songsDiv.appendChild(card);
    });

    function playSong(idx){
      currentIndex = idx;
      audio.src = songs[idx].url;
      titleEl.innerText = songs[idx].title;
      artistEl.innerText = songs[idx].artist;
      audio.play();
      isPlaying = true;
      playBtn.innerText = '❚❚';
    }

    playBtn.onclick = () => {
      if(isPlaying){
        audio.pause();
        playBtn.innerText = '▶';
      } else {
        audio.play();
        playBtn.innerText = '❚❚';
      }
      isPlaying = !isPlaying;
    };

    document.getElementById('next').onclick = () => {
      let nextIdx = (currentIndex + 1) % songs.length;
      playSong(nextIdx);
    };
    document.getElementById('prev').onclick = () => {
      let prevIdx = (currentIndex - 1 + songs.length) % songs.length;
      playSong(prevIdx);
    };

    // Auto play first song
    if(songs.length) playSong(0);
  </script>
</body>
</html>
