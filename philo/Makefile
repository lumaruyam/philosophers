NAME = philo

CC = cc

FLAGS = -Wall -Wextra -Werror -I ./inc/

SRC_PATH = ./src/

SRC = init.c main.c monitor.c routines.c threads.c utils.c
SRCS = $(addprefix $(SRC_PATH), $(SRC))
OBJS = $(SRCS:.c=.o)

all: $(NAME)

$(NAME): $(OBJS)
	@$(CC) $(FLAGS) $(OBJS) -o $(NAME)

clean:
	@$(RM) $(OBJS)

fclean: clean
	@$(RM) $(NAME)

re: fclean all

.PHONY: all clean fclean re
