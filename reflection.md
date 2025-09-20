# Reflection

Setting up Django for the first time was a challenging but rewarding process. At the beginning, I faced an issue where the `python` command was not recognized in my terminal. I solved this by properly installing Python and ensuring that it was added to the system PATH. After that, I was able to install Django using `pip install django`.

Another challenge was the error `TemplateDoesNotExist`, which happened because my templates were not placed in the correct folder. Initially, I put the HTML files inside the app folder without configuring Django to look for them. I fixed this by creating a global `templates` directory and updating the `settings.py` file so that Django could locate my HTML templates. This also allowed me to use template inheritance more cleanly.

I also learned how to run the Django development server and test my project on `http://127.0.0.1:8000/`. Finally, I set up a GitHub repository and pushed my project, which helped me practice version control. Overall, these steps gave me a clear understanding of how Django projects are structured, and I gained confidence in solving errors and configuring the environment correctly.
