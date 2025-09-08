# QR-Code-Controlled-Door-Lock-
Door opens only if the correct QR code is scanned.
import cv2
from pyzbar import pyzbar
import time

# List of authorized QR codes
authorized_codes = ["ABC123", "HOME2025", "DOOROPEN"]

def decode_qr(frame):
    """Detect and decode QR codes in a frame."""
    qr_codes = pyzbar.decode(frame)
    for qr in qr_codes:
        qr_data = qr.data.decode("utf-8")
        x, y , w, h = qr.rect
        # Draw rectangle around QR
        cv2.rectangle(frame, (x,y), (x+w, y+h), (0,255,0), 2)
        cv2.putText(frame, qr_data, (x, y-10), cv2.FONT_HERSHEY_SIMPLEX, 
                    0.9, (255,0,0), 2)

        # Check authorization
        if qr_data in authorized_codes:
            cv2.putText(frame, "ACCESS GRANTED", (50,50), 
                        cv2.FONT_HERSHEY_SIMPLEX, 1, (0,255,0), 3)
            print(f"[OK] QR Code: {qr_data} -> Access Granted! Door Unlocked.")
            time.sleep(2)  # simulate door unlock delay
        else:
            cv2.putText(frame, "ACCESS DENIED", (50,50), 
                        cv2.FONT_HERSHEY_SIMPLEX, 1, (0,0,255), 3)
            print(f"[X] QR Code: {qr_data} -> Access Denied! Unauthorized.")
            time.sleep(2)

    return frame

# Open webcam
cap = cv2.VideoCapture(0)

print("Scan your QR Code...")
while True:
    ret, frame = cap.read()
    if not ret:
        break

    frame = decode_qr(frame)
    cv2.imshow("QR Code Door Lock", frame)

    # Press 'q' to quit
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()
