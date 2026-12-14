
import streamlit as st
import sqlite3, hashlib, base64
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
import io

# ---------- DATABASE ----------
def get_db():
conn = sqlite3.connect("users.db", check_same_thread=False)
conn.execute("CREATE TABLE IF NOT EXISTS users (email TEXT PRIMARY KEY, name TEXT, password TEXT, field TEXT, pic TEXT)")
conn.execute("CREATE TABLE IF NOT EXISTS messages (sender TEXT, channel TEXT, msg TEXT)")
return conn
conn = get_db()

def hash_pw(pw): return hashlib.sha256(pw.encode()).hexdigest()

def show_pic(pic_data, width=100):
if pic_data:
try:
st.image(base64.b64decode(pic_data), width=width)
except: pass

st.set_page_config(page_title="EngiMate by Agbenyo Mensah Patrick", page_icon="??")
st.title("?? EngiMate - Engineering Research App")
st.caption("Created by **Agbenyo Mensah Patrick** | For All Engineers")

if "user" not in st.session_state:
st.session_state.user = None
st.session_state.user_email = None
st.session_state.user_pic = None
st.session_state.user_field = None

FIELDS = ["Civil", "Mechanical", "Electrical", "Chemical", "Computer", "Petroleum", "Biomedical", "General"]
CHANNELS = ["General", "Civil", "Mechanical", "Electrical", "Chemical", "Computer", "Petroleum", "Biomedical"]

# ---------- SIGN IN / SIGN UP ----------
with st.sidebar:
st.header("Account")
if st.session_state.user is None:
st.info("?? Welcome to EngiMate")
choice = st.radio("Choose", ["Sign In", "Sign Up"])
email = st.text_input("Email")
password = st.text_input("Password", type="password")
if choice == "Sign Up":
st.write("**First Sign Up Page**")
# YOUR NAME PRE-FILLED
name = st.text_input("Full Name", value="Agbenyo Mensah Patrick")
field = st.selectbox("Your Engineering Field", FIELDS)
pic_file = st.file_uploader("Upload Profile Picture", type=["jpg","png","jpeg"])
pic_data = ""
if pic_file:
pic_data = base64.b64encode(pic_file.read()).decode()
show_pic(pic_data, 100)
if st.button("Create Account"):
try:
conn.execute("INSERT INTO users VALUES (?,?,?,?,?)", (email, name, hash_pw(password), field, pic_data))
conn.commit()
st.success(f"Welcome {name}! Account created. Now Sign In.")
except:
st.error("Email already exists")
else:
if st.button("Sign In"):
row = conn.execute("SELECT name, password, field, pic FROM users WHERE email=?", (email,)).fetchone()
if row and row[1] == hash_pw(password):
st.session_state.user = row[0]
st.session_state.user_field = row[2]
st.session_state.user_pic = row[3]
st.session_state.user_email = email
st.rerun()
else:
st.error("Wrong email or password")
else:
# PROFILE WITH PICTURE
show_pic(st.session_state.user_pic, 120)
st.write(f"**{st.session_state.user}**")
st.write(f"Field: {st.session_state.user_field}")
st.write(f"Email: {st.session_state.user_email}")
# Change picture
new_pic = st.file_uploader("Change Profile Picture", type=["jpg","png","jpeg"], key="change_pic")
if new_pic:
new_data = base64.b64encode(new_pic.read()).decode()
conn.execute("UPDATE users SET pic=? WHERE email=?", (new_data, st.session_state.user_email))
conn.commit()
st.session_state.user_pic = new_data
st.rerun()
if st.button("Sign Out"):
st.session_state.user = None
st.rerun()


menu = st.sidebar.radio("Go to", ["Research Tools", "Engineer Chat - All Fields", "AI Tutor + Animation"])

# ---------- RESEARCH TOOLS - ALL ENGINEERING ----------
if menu == "Research Tools":
st.header("?? Research Tools - All Engineering")
category = st.selectbox("Choose Engineering Area",
["Numerical Analysis", "Civil / Structural", "Mechanical / Thermo-Fluids", "Electrical", "General Engineering"])
st.write(f"Logged in as: **{st.session_state.user}** ({st.session_state.user_field})")

if category == "Numerical Analysis":
tool = st.selectbox("Pick a tool", ["Curve Fitting", "LU Decomposition", "Plot a Function"])
if tool == "Curve Fitting":
h_text = st.text_input("Heights", "0,1.7,1.9,2.4,2.8,4.0")
f_text = st.text_input("Flows", "0,2.8,3.7,4.1,5.6,11.1")
if st.button("Fit Curves"):
H = np.array([float(x) for x in h_text.split(",")]); F = np.array([float(x) for x in f_text.split(",")])
h_smooth = np.linspace(H.min(), H.max(), 100)
fig, ax = plt.subplots(); ax.scatter(H, F, color='blue', label='Data')
for deg, label in [(1,"Linear"), (2,"Quadratic"), (3,"Cubic")]:
model = np.poly1d(np.polyfit(H, F, deg)); ax.plot(h_smooth, model(h_smooth), label=label); st.write(f"**{label}:** {model}")
ax.legend(); ax.grid(True); st.pyplot(fig)
elif tool == "LU Decomposition":
A = np.array([[2.,1.,1.],[4.,-6.,0.],[-2.,7.,2.]]); b = np.array([5.,-2.,9.])
st.write("A =", A); st.write("b =", b)
if st.button("Solve"):
st.write("Solution x =", np.linalg.solve(A, b))
else:
x = np.linspace(-2,4,1000); y = 3.5*np.exp(-0.5*x)*np.cos(6*x)
fig, ax = plt.subplots(); ax.plot(x,y); ax.grid(True); ax.set_title("xmax"); st.pyplot(fig)

elif category == "Civil / Structural":
tool = st.selectbox("Pick a tool", ["Beam Bending - Max Deflection", "Column Buckling (Euler)", "Concrete Mix Estimator"])
if tool == "Beam Bending - Max Deflection":
L = st.number_input("Beam Length L (m)", value=5.0); P = st.number_input("Point Load P (kN)", value=10.0)
E = st.number_input("E (GPa)", value=200.0); I = st.number_input("I (cm4)", value=1000.0)
if st.button("Calculate"):
I_m4 = I*1e-8; delta = (P*1000)*(L**3)/(48*E*1e9*I_m4)*1000
st.success(f"Max Deflection = {delta:.2f} mm")
x = np.linspace(0,L,100); y = -np.sin(np.pi*x/L)*delta
fig, ax = plt.subplots(); ax.plot(x,y); ax.set_title("Beam Deflection Shape"); ax.grid(True); st.pyplot(fig)
elif tool == "Column Buckling (Euler)":
L = st.number_input("Length (m)", value=3.0); E2 = st.number_input("E (GPa)", value=200.0); I2 = st.number_input("I (cm4)", value=500.0)
if st.button("Calculate Buckling Load"):
Pcr = (np.pi**2 * E2*1e9 * I2*1e-8)/(L**2)/1000
st.success(f"Critical Buckling Load Pcr = {Pcr:.2f} kN")
else:
vol = st.number_input("Concrete Volume (m3)", value=1.0)
if st.button("Estimate"):
st.write(f"Cement: {vol*6:.1f} bags, Sand: {vol*0.5:.2f} m3, Gravel: {vol*1.0:.2f} m3")

elif category == "Mechanical / Thermo-Fluids":
tool = st.selectbox("Pick a tool", ["Damped Vibration", "Heat Conduction", "Fluid Flow - Bernoulli / Pipe"])
if tool == "Damped Vibration":
st.write("y = A * e^(-c*t) * cos(w*t)")
A = st.slider("Amplitude A", 1.0, 5.0, 3.5); c = st.slider("Damping c", 0.0, 1.0, 0.3)
t = np.linspace(0,10,300); y = A*np.exp(-c*t)*np.cos(3*t)
fig, ax = plt.subplots(); ax.plot(t,y); ax.grid(True); st.pyplot(fig)
elif tool == "Heat Conduction":
T1 = st.number_input("Hot Temp °C", value=100.0); k = st.number_input("k (W/mK)", value=50.0); L = st.number_input("Length m", value=1.0)
if st.button("Calculate Heat Flux"):
q = k*(T1-25)/L; st.success(f"Heat Flux q = {q:.2f} W/m2")
else:
v = st.number_input("Velocity (m/s)", value=2.0); D = st.number_input("Pipe Diameter (m)", value=0.1)
if st.button("Calculate Flow Rate"):
Q = 3.1416*(D**2)/4*v; st.success(f"Flow Rate Q = {Q:.4f} m3/s")

elif category == "Electrical":
tool = st.selectbox("Pick a tool", ["Ohm's Law + Power", "RC Circuit Charging"])
if tool == "Ohm's Law + Power":
V = st.number_input("Voltage V", value=12.0); R = st.number_input("Resistance Ohms", value=4.0)
if st.button("Calculate"):
I = V/R; P = V*I; st.success(f"Current I = {I:.2f} A, Power P = {P:.2f} W")
else:
R = st.number_input("R Ohms", value=1000.0); C = st.number_input("C microF", value=100.0)
t = np.linspace(0, 5*R*C*1e-6, 100); Vc = 5*(1-np.exp(-t/(R*C*1e-6)))
fig, ax = plt.subplots(); ax.plot(t,Vc); ax.set_xlabel("Time s"); ax.set_ylabel("Vc V"); ax.grid(True); st.pyplot(fig)

else:
tool = st.selectbox("Pick a tool", ["Unit Converter", "Projectile Motion"])
if tool == "Unit Converter":
val = st.number_input("Value", value=1.0); conv = st.selectbox("Convert", ["m to ft", "kg to lb", "°C to °F", "kPa to psi"])
if st.button("Convert"):
if conv=="m to ft": st.success(f"{val*3.281:.2f} ft")
elif conv=="kg to lb": st.success(f"{val*2.205:.2f} lb")
elif conv=="°C to °F": st.success(f"{val*9/5+32:.2f} °F")
else: st.success(f"{val*0.145:.2f} psi")
else:
v0 = st.number_input("Velocity m/s", value=20.0); ang = st.number_input("Angle deg", value=45.0)
t = np.linspace(0, 2*v0*np.sin(np.radians(ang))/9.81, 100); x = v0*np.cos(np.radians(ang))*t; y = v0*np.sin(np.radians(ang))*t - 4.9*t**2
fig, ax = plt.subplots(); ax.plot(x,y); ax.grid(True); st.pyplot(fig)

# ---------- CHAT - ALL FIELDS ----------
elif menu == "Engineer Chat - All Fields":
st.header("?? Engineer Chat - All Fields")
channel = st.selectbox("Choose Channel / Field", CHANNELS)
st.write(f"You are chatting as **{st.session_state.user}** in **{channel}** channel")
msg = st.text_input("Type your message")
if st.button("Send"):
if msg:
conn.execute("INSERT INTO messages VALUES (?,?,?)", (st.session_state.user, channel, msg)); conn.commit(); st.rerun()
st.divider()
st.subheader(f"#{channel} Chat")
rows = conn.execute("SELECT sender, msg FROM messages WHERE channel=? ORDER BY rowid DESC LIMIT 50", (channel,)).fetchall()
for sender, m in reversed(rows):
st.write(f"**{sender}:** {m}")
st.caption("Channels: General, Civil, Mechanical, Electrical, Chemical, Computer, Petroleum, Biomedical")

# ---------- AI TUTOR ----------
else:
st.header("?? AI Tutor + Animation")
topic = st.selectbox("Pick Topic", ["Damped Vibration", "Beam Bending", "Heat Conduction", "Projectile Motion", "Ohm's Law", "Column Buckling"])
if st.button("Explain + Animate"):
if topic == "Damped Vibration":
st.write("**AI:** Vibration loses energy, amplitude shrinks. y = A*e^(-c*t)*cos(w*t)")
t = np.linspace(0,10,200); y = np.exp(-0.3*t)*np.cos(3*t)
fig, ax = plt.subplots(); ax.set_xlim(0,10); ax.set_ylim(-1.2,1.2); ax.grid(True)
line, = ax.plot([], [], lw=2)
def update(i): line.set_data(t[:i], y[:i]); return line,
ani = animation.FuncAnimation(fig, update, frames=len(t), interval=20)
buf = io.BytesIO(); ani.save(buf, writer='pillow', fps=30); st.image(buf.getvalue())
elif topic == "Beam Bending":
st.write("**AI:** Beam bends most in middle. Deflection depends on load, length, E and I.")
x = np.linspace(0,10,100); y = -np.sin(np.pi*x/10)
fig, ax = plt.subplots(); ax.plot(x,y); ax.grid(True); st.pyplot(fig)
elif topic == "Heat Conduction":
st.write("**AI:** Heat flows hot to cold. q = -k*dT/dx")
x = np.linspace(0,10,100); T = 100*np.exp(-0.3*x)
fig, ax = plt.subplots(); ax.plot(x,T); ax.grid(True); st.pyplot(fig)
elif topic == "Projectile Motion":
st.write("**AI:** Projectile = parabola. Gravity pulls down.")
t = np.linspace(0,2,100); x = 10*t; y = 10*t-4.9*t**2
fig, ax = plt.subplots(); ax.plot(x,y); ax.grid(True); st.pyplot(fig)
elif topic == "Ohm's Law":
st.write("**AI:** V = I * R. More voltage = more current. More resistance = less current.")
R = np.linspace(1,10,100); I = 12/R
fig, ax = plt.subplots(); ax.plot(R,I); ax.set_xlabel("R Ohms"); ax.set_ylabel("I Amps"); ax.grid(True); st.pyplot(fig)
else:
st.write("**AI:** Long column buckles under load. Pcr = pi^2 * E * I / L^2")
L = np.linspace(1,5,100); Pcr = (np.pi**2*200e9*500e-8)/(L**2)/1000
fig, ax = plt.subplots(); ax.plot(L,Pcr); ax.set_xlabel("Length m"); ax.set_ylabel("Pcr kN"); ax.grid(True); st.pyplot(fig)
