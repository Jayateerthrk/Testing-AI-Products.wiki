LLM used to perform the tasks here.

What user does:
1. Logs in 
2. Opens the file upload page
3. Uploads the PDF file
4. Clicks on 'Populate' button
4. Data is populated in the corresponding fields of the application

Now, lets see, what happens in the background.

**User uploads PDF → Application backend reads the PDF → Application makes an API call to the LLM, sending the PDF content in the request → LLM returns extracted data → App populates the fields.**

You might be wondering why LLM or AI is required here.

Here is the reason:
The LLM is required because extracting text is easy. But understanding what the text means in context is hard. And that is the actual problem being solved here by the application.

What should be considered here:
1. How the pdf content is sent in API call - is it the entire content in one window or in chunks?
2. How the content is retrieved - is it by OCR or something else?
3. What is the maximum PDF file size allowed?
4. HOW many PDFs can be uploaded - one or multiple?
5. Is the LLM model fixed and pinned or floating?
6. Are we using foundational model of fine tuned model?

