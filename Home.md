Welcome to the newsriver wiki!

# How it works

After the Django server is up, you can visit http://127.0.0.1:8000/ to see the newest unread headlines. You can also visit particular tags to display unread news on those tags, such as http://127.0.0.1:8000/iran to see articles about Iran. Once you visit a new tag, the tag will be added to the watch list and fetched on next refresh.

Currently the headlines are refreshed every 15 minutes (max 10 tags per refresh). (Note: As of now I don't have a supervisor, so the celery worker and heartbeat has to be started manually from command line  for automatic refresh).

Currently it works on SQLite, because I want the development version to have batteries included. The final version will be based on PostgreSQL.

# Goal

I'm very interested in geopolitics and generally news and I love news aggregators. However, I usually either click a headline and read it the first time I see it, or I don't want to read it at all. Thus I want a news aggregator which shows every headline only once, and then replaces it with another unread headline - after all, there is quite a lot of interesting stuff going on all the time, isn't it?

The final goal is to have a django-based web app designed for mobile, on which I would simply swipe a headline to save it, or never see it again.

# Dependencies

Apart from the dependencies listed in requirements.txt **you will need NewsApi key** to make it work work. You can get a NewsApi key for free at www.newsapi.org. The tool gets the key from **environmental variable NA_KEY, so you have to create one in your system/virtual environment, otherwise it won't start.**

[Powered by NewsApi.org](www.newsapi.org)

# Work in progress
The tool is a project I'm building mainly to develop my skills and it may not work properly, however I'm doing my best to ensure the published commits are in working state.

# Contribution
As I'm working on it for learning purposes, I would like to develop it by myself - sorry about that. However, if you want to contribute or just see the project finished, you can help by leaving a motivating comment, suggestions, advice and reporting bugs/problems/things I could to better. I would surely appreciate that.