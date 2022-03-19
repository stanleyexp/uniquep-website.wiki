prepare requirements.txt \
`poetry export -f requirements.txt > requirements.txt`


Builder for Python WSGI applications on Vercel \
[@jgtvares/py-vercel](https://github.com/jgtvares/py-vercel)


vercel.json
```json
{
    "github": {
        "silent": true
    },
    "builds": [
        {
            "src": "uniquep/wsgi.py",
            "use": "@jgtvares/py-vercel"
        }
    ],
    "routes": [
        {
            "src": "/(.*)",
            "dest": "uniquep/wsgi.py"
        }
    ]
}
```