# i2v-demo

Below you can see a working Image-to-Video pipeline. The process is as follows:

## Phase 1: Setting up request.
- User selects image to work with
- User selects to use a prompt preset for a specific type of ad or to create their own prompt
- User selects if they want extra keyframes generated to use as video's starting and/or final points (depending on model).
- User selects model to work with (Kling 2.5 Turbo, Kling 2.6, Kling O1)
- User selects amount of videos to be generated
- User click generate

## Phase 2: Building pipeline
- Base I2V structure is in place when generating through this tool.
- Structure is as follows: 

<img width="1607" height="1036" alt="Image" src="https://github.com/user-attachments/assets/d78e5a29-89be-49e5-bb08-1fa77c84be07" />

- Every part of the process is its own function
- Based on selected functions an AWS State machine is created
- This structure in the future a node-based canvas can be achieved with custom steps


## Phase 3: Processing request
- User's image/s are uploaded to fal and a personal S3 Bucket on AWS
- User's images are analysed for outstanding colors, object in picture and style/mood of the picture. Analysis done with Gemini-3-Flash
- Brand analysis and keyframe prompr instructions are sent to gemini to create a unique prompt for keyframe generation
- That prompt and original image are sent to nano banana for keyframe generation
- The user's prompt for the video or preset prompt is sent to a prompt optimizer for video generation.
- Optimized prompt plus generated keyframes are sent to video generation model. 
- Video saved to S3 and reutned to user.

https://github.com/user-attachments/assets/d5a182fb-55b4-4148-a961-dc1413329b8e