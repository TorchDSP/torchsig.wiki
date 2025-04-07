We appreciate open-source contributions! And if you would like to contribute but are not sure where to start, take a look at our [issues](https://github.com/TorchDSP/torchsig/issues), [Roadmap](https://github.com/TorchDSP/torchsig/wiki/Roadmap), or [Discussions](https://github.com/TorchDSP/torchsig/discussions). If you would like to run an idea by us, feel free to open a [Feature Request](https://github.com/TorchDSP/torchsig/issues/new?template=feature_request.yml).

Issues marked with [help wanted](https://github.com/TorchDSP/torchsig/labels/help%20wanted) are a good place to look for features we would like help with!


## Steps
Once you have your idea, follow the steps below to ensure your feature gets into the main branch:
- [ ] Fork our repo and make changes
- [ ] Pre-Pull Request
  - [ ] Confirm Tests
    - [ ] Write/update unit tests in `tests/`
    - [ ] Run Pytest from root directory: `pytest`
      - Should all pass
  - [ ] Confirm Code Style
    - [ ] Run Pylint from root directory: `pylint --rcfile=.pylintrc torchsig`
      - Score must be > 9/10
- [ ] Make a Pull Request
  - Give us some time to review it
- [ ] Merge into main, nice!

## Resources
[PEP 8 Python Style Guide](https://peps.python.org/pep-0008/)

[Google-style Docstrings](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html)

[Pytest Docs](https://docs.pytest.org/en/stable/)

[Pytest-Cov Docs](https://pytest-cov.readthedocs.io/en/latest/readme.html)

[Pylint Docs](https://pylint.readthedocs.io/en/stable/)
