# laravel-docker

🐳 Generic docker image for Laravel Applications

[![Docker Badge](https://img.shields.io/docker/pulls/lorisleiva/laravel-docker)](https://hub.docker.com/r/lorisleiva/laravel-docker/)

| Tags   | PHP version | Architecture | Features                                                                                                        |
|--------|-------------|-------------|-----------------------------------------------------------------------------------------------------------------|
| 8.3    | 8.3         | amd64/arm64 | ✅ Everything.                                                                                                   |
| 8.4    | 8.4         | amd64/arm64 | ✅ Everything.                                                                                                   |
| 8.5    | 8.5         | amd64/arm64 | ✅ Everything.                                                                                                   |
| 8.6    | 8.6         | amd64/arm64 | ⚠️ Everything but using pre-releases of `redis`, `imagick` and `xdebug` until they ship stable PHP 8.6 support. |
| stable | **8.5**     | amd64/arm64 | 🔗 Aliases the latest stable version of PHP that supports all features of this docker image.                    |
| latest | **8.6**     | amd64/arm64 | 🔗 Aliases the latest stable version of PHP available (even if that version does not support all features yet). |

#### Use within your GitLab's pipelines.

- [Run test suite and check codestyle](http://lorisleiva.com/using-gitlabs-pipeline-with-laravel/)
- [Build, test and deploy your Laravel application](http://lorisleiva.com/laravel-deployment-using-gitlab-pipelines/)
