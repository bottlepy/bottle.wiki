![Bottle Logo](http://bottlepy.org/docs/dev/_static/logo_nav.png)

Bottle is a fast and simple micro-framework for small web-applications.

## Example

    from bottle import route, run
    @route('/hello/<name>')
    def hello(name):
        return 'Hello, %s' % name
    run(host='localhost', port=8080)
    # --> http://localhost:8080/hello/world


## Links

* [Bottle Homepage and Documentation](http://bottlepy.org/)
* [Python Package Index Page](http://pypi.python.org/pypi/bottle)
* [Github Project Page](http://github.com/bottlepy/bottle)
* [Python online courses](https://skillcombo.com/topic/python/)