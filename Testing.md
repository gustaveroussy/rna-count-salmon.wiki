You just finished the steps described in [Installation]() and you need to know if everything works as expected. Let's go through testing options:

## Unit testing

Scripts embedded within this pipeline can be tested with `pytest`. Go within the tests sub-directory and run:

```{sh}
cd tests/
make all-unit-tests
```

Separate tests can be run on each script with:

```{sh}
make config-tests
make design-tests
make aggregation-tests
```

## Sanity testing

The sanity tests are used for continuous integration, just go within the tests sub-directory and run:

```{sh}
cd tests/
make conda-tests
make ci-tests
```

## Smoke testing

Future smoke tests will be included for each bug fix after version 1.1


## Continuous Integration

Automatic continuous integration is still under development
