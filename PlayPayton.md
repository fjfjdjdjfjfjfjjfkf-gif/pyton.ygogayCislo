
try:
    import random as rt
    import json
    vremz = ()
    def klear():
        inventory["respekt"] = 0
        inventory["pobed"] = 0
        inventory["proigrish"] = 0
        inventory["igr"] = 0
    def Eror():
        print("")
        print("\033[31mОшибка Синтекса-вероятние всего вы написали буквы\033[0m")
        print("")
    with open ("save.json") as file :
        inventory = json.load(file)

    with open("save.json","w") as file:
        json.dump(inventory,file,indent=2)
    def save_stats():
        with open("save.json", "w") as file:
            json.dump(inventory, file, indent=2)
    try:
        with open("save.json") as file:
            inventory = json.load(file)

    except FileNotFoundError:
        inventory = {
        "pobed": 0,
        "proigrish": 0,
        "igr": 0,
        "respekt": 0,
        "vremzvhoda": 0
        }

    except json.JSONDecodeError:
        print("Файл статистики повреждён!")
        inventory = {
        "pobed": 0,
        "proigrish": 0,
        "igr": 0,
        "respekt": 0,
        "vremzvhoda": 0
        }
    while True:

        print("Игра угадай число.")
        print("1 - ты загадываешь я отгадываю")
        print("2 - я загадываю ты отгадываешь")
        print("3 - игра с другом")
        print("4 - завершить игру")
        print("5 - статистика")
        print("6 - Кинуть Респект Разработчку") 
        print("7 - Связь с разработчиком")
        print("8 - Очистить Статистику")
        
        
        try:
            vibor = int(input("номер выбора: ").strip())
            if vibor == 8:
                klear()
                input("Нажмите enter")
            if vibor == 7:
                print("Номер Телефона - 89530620919")
                print("Почта - mashkeev13@bk.ru")
                input("Нажмите enter")
            
            if vibor == 6:
                inventory["respekt"] = inventory["respekt"] + 1
                print("Потвердите чтобы кинуть респект")
                input("Нажмите Enter")
                save_stats()
                
            if vibor == 5:
                    print("")
                    print("")
                    print("==Статистика==")
                    print("Побед :",inventory["pobed"])
                    print("Порожений :",inventory["proigrish"])
                    print("Игр Всего Сыграно:" ,inventory["igr"])
                    print("Кинуто Респектов Разработчиков:" ,inventory["respekt"])
                    print("")
                    print("")
                    input("Нажмите enter")
            if vibor == 4:
                break
            if vibor == 1:
                inventory["igr"] = inventory["igr"] + 1
                save_stats()
                print("Отличтно ты отгадываешь")
                rondom = rt.randint(1, 100)
                print("Отлично я загадал")
                for ku in range(11):
                    if ku == 0:
                        vibor = int(input(f"Попытка {ku} :"))
                    else:
                        if vibor > 100 or vibor < 0:
                            print("Введите число от 1 до 100")
                        if vibor == rondom:
                            print("Вы угадали! Поздравляю")
                            inventory["pobed"] = inventory["pobed"] + 1
                            save_stats()
                            break
                        elif ku == 11:
                            print("Вы Проиграли(!")
                            print(f"Отлично Число было :{rondom}")
                            inventory["proigrish"] = inventory["proigrish"] + 1
                            save_stats()
                            break
                        elif vibor < rondom:
                            print("Моё число больше")
                            vibor = int(input(f"Попытка {ku} :"))                    
                        elif vibor > rondom:
                            print("Моё число меньше")
                            vibor = int(input(f"Попытка {ku} :"))
                        elif vibor > 100 or vibor < 0:
                            print("Введите число от 1 до 100")

            elif vibor == 2:
                inventory["igr"] = inventory["igr"] + 1
                save_stats()
                print("Окей загадывай в уме.")
                print("У меня 10 попыток)")
                low = 1
                high = 100
                ku = 0
                for i in range(11):
                    h = (low + high) // 2
                    ku = ku + 1
                    print(f"Попытка {ku}: я думаю число {h}")
                    print("1 - я победил")
                    print("2 - больше")
                    print("3 - меньше")
                    try:
                        t = int(input("Ваш выбор: "))
                    except ValueError:
                        print("")
                        print("\033[31mОшибка Синтекса-вероятние всего вы написали буквы\033[0m")
                        print("")
                        ku = ku - 1
                        continue
                    if t == 1:
                        print("Ура! Я угадал!")
                        inventory["proigrish"] = inventory["proigrish"] + 1
                        save_stats()
                        break
                    elif t == 2:
                        low = h + 1
                    elif t == 3:
                        high = h - 1
                    else:
                        print("Неверный выбор, попробуй снова")
                        ku = ku - 1
                        continue
                    if low > high:
                        print("Так не бывает! Ты жульничаешь.")
                        break
                else:
                    print("Я не угадал(")
                    inventory["pobed"] = inventory["pobed"] + 1
                    save_stats()

            elif vibor == 3:
                inventory["igr"] = inventory["igr"] + 1
                save_stats()
                print("Игра с другом.")
                print("Первый загадывает - второй отгадывает.")
                rondom = int(input("Игрок 1, загадай число от 1 до 100: "))
                for _ in range(50):
                    print()
                print("Игрок 2, отгадывай! У тебя 11 попыток")
                ku = 0
                for i in range(11):
                    if ku == 0:
                        ku = ku + 1
                        vibor = int(input(f"Попытка {ku} :"))
                        ku = ku + 1
                    else:
                        if vibor == rondom:
                            print("Вы угадали! Поздравляю")
                            ku = ku + 1
                            break
                        elif ku == 11:
                            print("Вы Проиграли(!")
                            break
                        elif vibor < rondom:
                            print("Моё число больше")
                            vibor = int(input(f"Попытка {ku} :"))
                            ku = ku + 1
                        elif vibor > rondom:
                            print("Моё число меньше")
                            vibor = int(input(f"Попытка {ku} :"))
                            ku = ku + 1
            else:
                print("Ошибка! Такого числа нету в меню")
                input("Нажмите enter")
        except ValueError:
            Eror()
            input("Нажмите enter")
except Exception as eror:
    print("Что-то пошло не так - " , eror)
    input("Нажмите enter")

