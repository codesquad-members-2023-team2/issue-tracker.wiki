```sql
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema issue_tracker
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema issue_tracker
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `issue_tracker` DEFAULT CHARACTER SET utf8 ;
USE `issue_tracker` ;

-- -----------------------------------------------------
-- Table `issue_tracker`.`user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`user` (
  `id` BIGINT(15) NOT NULL AUTO_INCREMENT,
  `login_id` VARCHAR(64) NOT NULL,
  `password` VARCHAR(64) NOT NULL,
  `profile_url` VARCHAR(512) NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `login_id_UNIQUE` (`login_id` ASC) VISIBLE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`label`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`label` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(64) NOT NULL,
  `background_color` CHAR(7) NULL,
  `font_color` CHAR(7) NULL,
  `description` VARCHAR(1024) NULL,
  `deleted` TINYINT(1) NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `name_UNIQUE` (`name` ASC) VISIBLE)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`milestone`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`milestone` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(64) NULL,
  `description` VARCHAR(1024) NULL,
  `completed_at` DATETIME NULL,
  `opened` TINYINT(1) NOT NULL DEFAULT 1,
  `deleted` TINYINT(1) NOT NULL DEFAULT 0,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`issue`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`issue` (
  `id` BIGINT(15) NOT NULL AUTO_INCREMENT,
  `user_id` BIGINT(15) NOT NULL,
  `milestone_id` INT NOT NULL,
  `title` VARCHAR(64) NOT NULL,
  `content` VARCHAR(4096) NOT NULL,
  `opened` TINYINT(1) NOT NULL DEFAULT 1,
  `created_at` DATETIME NOT NULL,
  `closed_at` DATETIME NULL,
  `deleted_at` DATETIME NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_issue_user_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_issue_milestone1_idx` (`milestone_id` ASC) VISIBLE,
  CONSTRAINT `fk_issue_user`
    FOREIGN KEY (`user_id`)
    REFERENCES `issue_tracker`.`user` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issue_milestone1`
    FOREIGN KEY (`milestone_id`)
    REFERENCES `issue_tracker`.`milestone` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`image`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`image` (
  `id` BIGINT(15) NOT NULL AUTO_INCREMENT,
  `issue_id` BIGINT(15) NOT NULL,
  `image_url` VARCHAR(512) NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_image_issue1_idx` (`issue_id` ASC) VISIBLE,
  CONSTRAINT `fk_image_issue1`
    FOREIGN KEY (`issue_id`)
    REFERENCES `issue_tracker`.`issue` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`issue_label`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`issue_label` (
  `issue_id` BIGINT(15) NOT NULL,
  `label_id` INT NOT NULL,
  PRIMARY KEY (`issue_id`, `label_id`),
  INDEX `fk_issue_label_label1_idx` (`label_id` ASC) VISIBLE,
  CONSTRAINT `fk_issue_label_issue1`
    FOREIGN KEY (`issue_id`)
    REFERENCES `issue_tracker`.`issue` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issue_label_label1`
    FOREIGN KEY (`label_id`)
    REFERENCES `issue_tracker`.`label` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`assignee`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`assignee` (
  `user_id` BIGINT(15) NOT NULL,
  `issue_id` BIGINT(15) NOT NULL,
  PRIMARY KEY (`user_id`, `issue_id`),
  INDEX `fk_assignee_issue1_idx` (`issue_id` ASC) VISIBLE,
  CONSTRAINT `fk_assignee_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `issue_tracker`.`user` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_assignee_issue1`
    FOREIGN KEY (`issue_id`)
    REFERENCES `issue_tracker`.`issue` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `issue_tracker`.`comment`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `issue_tracker`.`comment` (
  `id` BIGINT(15) NOT NULL AUTO_INCREMENT,
  `user_id` BIGINT(15) NOT NULL,
  `issue_id` BIGINT(15) NOT NULL,
  `content` VARCHAR(1024) NULL,
  `created_at` DATETIME NOT NULL,
  `updated_at` DATETIME NULL,
  `deleted_at` DATETIME NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_comment_user1_idx` (`user_id` ASC) VISIBLE,
  INDEX `fk_comment_issue1_idx` (`issue_id` ASC) VISIBLE,
  CONSTRAINT `fk_comment_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `issue_tracker`.`user` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_comment_issue1`
    FOREIGN KEY (`issue_id`)
    REFERENCES `issue_tracker`.`issue` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```