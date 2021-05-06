# Changelog
All notable changes to the scto Stata package will be documented in this file.

## 2021-03-23
### Fixed
**sctoapi**: Fixed an issue that was preventing the command to export media files into a directory with spaces.

**sctoapi**: Fixed an issue that was preventing the command to export data when the password contained special characters.

## 2020-05-05
### Fixed
**sctoapi**: Fixed and issue that was preventing the command to export data into a directory with spaces.

**sctoapi**: Fixed an issue that was preventing the command to export the CSV file whenever there were a "`" symbol in the data.

## 2020-04-23
### Added
**sctorezone**: Added the ability to allow for half hour shifts.

## 2020-04-13
### Added
Release of the **sctorezone** command.

## 2020-03-27
### Changed
**sctoapi**: Changed from digest authentication to basic authentication, as per [SurveyCTO release notes](https://docs.surveycto.com/release-notes/) for v2.70.0.

**sctoapi**: Changed the name of the exported CSV file to include "_WIDE" at the end.

### Fixed
**sctoapi**: Fixed an issue that was preventing the command from downloading audio files properly.

## 2019-12-04
### Added
Release of the **sctoapi** command.

## 2019-08-02
### Added
Release of the **sctomedia** command.

## 2019-01-30
### Added
Release of the **sctostreamcsv** command.

Release of the **sctostreamsum** command.