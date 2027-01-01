
import streamlit as st
import streamlit.components.v1 as components

st.set_page_config(
    page_title="Freaked Out | Disco Waves",
    page_icon="🪩",
    layout="centered"
)

st.markdown("""
<style>
.stApp {
    background: radial-gradient(circle at top,
    #35105c, #10001f 55%, #05000c);
    color: white;
}

h1, h2, h3, p {
    text-align: center;
}

.disco-title {
    text-align: center;
    font-size: 45px;
    font-weight: 900;
    letter-spacing: 5px;
    color: #ff4de1;
    text-shadow:
      0 0 10px #ff00dd,
      0 0 25px #a000ff,
      0 0 45px #00d9ff;
}

.artist {
    text-align: center;
    color: #00eaff;
    font-size: 20px;
    letter-spacing: 4px;
}

.disco-card {
    padding: 30px;
    border-radius: 25px;
    border: 1px solid #d946ef;
    background: rgba(40, 0, 65, 0.7);
    box-shadow: 0 0 25px #a000ff;
    text-align: center;
}

.stButton button {
    background: linear-gradient(90deg,
    #ff00cc, #7b2cff, #00d9ff);
    color: white;
    border: none;
    border-radius: 30px;
    font-weight: bold;
}
</style>
""", unsafe_allow_html=True)

st.markdown("""
<div class="disco-title">🪩 DISCO WAVES 🪩</div>
<p class="artist">FEEL THE ELECTRIC RHYTHM</p>
""", unsafe_allow_html=True)

components.html("""
<div style="height:130px;display:flex;
justify-content:center;align-items:center;gap:9px;">
<style>
.bar {
 width:10px;
 border-radius:20px;
 background:linear-gradient(#ff00cc,#8b5cf6,#00eaff);
 box-shadow:0 0 12px #e000ff;
 animation:dance 0.8s ease-in-out infinite alternate;
}
.bar:nth-child(2n) {animation-duration:0.55s;}
.bar:nth-child(3n) {animation-duration:1s;}
@keyframes dance {
 from {height:15px;}
 to {height:110px;}
}
</style>
""" + "".join(
    '<div class="bar"></div>' for _ in range(21)
) + """
</div>
""", height=145)

st.markdown("""
<div class="disco-card">
<h1>🎵</h1>
<h2 style="color:#ff4de1;">FREAKED OUT</h2>
<p style="color:#00eaff;">FAT PAPI</p>
<p>✦ ENTER THE DISCO UNIVERSE ✦</p>
</div>
""", unsafe_allow_html=True)

st.write("")

track_id = st.text_input(
    "🎧 Spotify Track ID",
    placeholder="Paste your track ID here"
)

if track_id:
    if len(track_id) == 22 and track_id.isalnum():
        components.html(f"""
        <iframe
        src="https://open.spotify.com/embed/track/{track_id}"
        width="100%" height="152"
        frameborder="0"
        allow="autoplay; clipboard-write;
        encrypted-media; fullscreen; picture-in-picture">
        </iframe>
        """, height=165)
    else:
        st.error("Please enter a valid Spotify Track ID.")

st.markdown("---")

st.markdown("""
<p style="color:#d946ef;">
🪩 LOST IN THE MUSIC • LIVE THE BEAT 🪩
</p>
""", unsafe_allow_html=True)
