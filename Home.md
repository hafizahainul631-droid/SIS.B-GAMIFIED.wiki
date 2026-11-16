Welcome to the SIS.B-GAMIFIED wiki!
import cv2, math
import mediapipe as mp

pose = mp.solutions.pose.Pose()
draw = mp.solutions.drawing_utils
cap = cv2.VideoCapture(0)

def sudut(a, b, c):
    r = math.atan2(c.y-b.y, c.x-b.x) - math.atan2(a.y-b.y, a.x-b.x)
    s = abs(math.degrees(r))
    return 360 - s if s > 180 else s

while cap.isOpened():
    ok, frame = cap.read()
    if not ok:
        break
    hasil = pose.process(cv2.cvtColor(frame, cv2.COLOR_BGR2RGB))
    if hasil.pose_landmarks:
        draw.draw_landmarks(frame, hasil.pose_landmarks,
                            mp.solutions.pose.POSE_CONNECTIONS)
        lm = hasil.pose_landmarks.landmark
        P = mp.solutions.pose.PoseLandmark
        s = sudut(lm[P.LEFT_SHOULDER], lm[P.LEFT_ELBOW], lm[P.LEFT_WRIST])
        cv2.putText(frame, f"Siku: {int(s)}", (20, 40),
                    cv2.FONT_HERSHEY_SIMPLEX, 1, (0, 255, 0), 2)
    cv2.imshow("Ujian", frame)
    if cv2.waitKey(1) & 0xFF == 27:  # tekan ESC untuk keluar
        break

cap.release()
cv2.destroyAllWindows()
