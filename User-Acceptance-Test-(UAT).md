**Test: Sign in**
1. Enter invalid credentials 
> Expected: the portal should notify user with an appropriate prompt

> Result: PASS

2. Enter valid credentials
> Expected: the portal should redirect to user dashboard 

> Result: PASS

**Test: Signup**
1. Enter invalid registration #
> Expected: the portal should notify user with an appropriate prompt

> Result:PASS

2. Enter valid registration #
> Expected: the portal should send an otp to user's email and provide entry points for otp

> Result:PASS

3. Enter invalid otp
> Expected: the portal should notify user with an appropriate prompt

> Result:PASS

4. Enter valid otp
> Expected: the portal should provide entry points for password and username

> Result:PASS

5. Duplicate sign up
> Expected: the portal should notify user with an appropriate prompt 

> Result:PASS

**Test: video upload**
1. Upload a non video format
> Expected: the portal should notify user with an appropriate prompt 

> Result:PASS

2. Upload video with length > 15mins
> Expected: the portal should notify user with an appropriate prompt 

> Result:PASS

3. Upload a video with length within 15mins
> Expected: success message with video listed in the user's video library

> Result:PASS

**Test: video interactions**
1. Add to favorites 
> status:PASS

2. Remove from favorites 
> status:PASS

3. Thumbs up a video
> status:PASS

4. Thumbs down a video
> status:PASS

5. Share a video
> status:

6. Comment on a video
> status:

7. Start watching, the continue
> status: