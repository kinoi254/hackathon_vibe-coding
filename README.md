

---

# Accio

A web application for uploading, viewing, and sharing images—exclusively for paid users. Built with Flask.

## Features

- **User Authentication:** Simple login system to manage user access.
- **Paywall:** Users must make a one-time PayPal payment to access the app’s features.
- **Restricted Access:** Only paid users can access any part of the application.
- **Image Uploads:** Upload images to a gallery. Images are displayed one at a time; deletion is disabled.
- **Gallery:** View uploaded images in a simple gallery view.
- **Branding:** Includes the Accio SVG logo and branding.
- **Static Files:** Flask is configured to serve images and other static files from the `static/uploads` directory.

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kinoi254/hackathon_vibe-coding.git
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Set up environment variables:**  
   Create a `.env` file and set your secret keys, PayPal API credentials, etc.

4. **Run the app:**
   ```bash
   flask run
   ```

## Usage

1. Register or log in with your credentials.
2. Complete the one-time payment via PayPal.
3. Upload images and view your gallery.

## Project Structure

```
hackathon_vibe-coding/
│
├── app.py                # Main Flask app
├── templates/            # HTML templates
├── static/
│   └── uploads/          # Uploaded images
├── accio-logo.svg        # Branding logo
├── requirements.txt      # Python dependencies
└── README.md
```

## License

[MIT](LICENSE)

---

