import time
from botcity.web.browsers.chrome import default_options
from webdriver_manager.chrome import ChromeDriverManager
from botcity.web import *
from datetime import datetime
from botcity.plugins.excel import *

class Bot:
    def bot(self):
        # Read Excel Activity
        # Displayname: Ler dados da planilha de fornecedores
        excelBot = BotExcelPlugin()
        file_or_path = "C:\\Users\\camar\\Desktop\\Python RPA\\Lista_exemplo.xlsx"

        lista_fornecedores = excelBot.read(file_or_path=file_or_path).as_list(sheet="lista")[1:]
        # Open Browser Activity
        # Displayname: Abrir site de cadastro de fornecedores
        webDriverPath = ChromeDriverManager().install()
        webBot = WebBot()
        webBot.driver_path = webDriverPath
        webBot.browser = Browser.CHROME
        webBot.headless = False
        webBotDef_options = default_options()
        webBotDef_options.add_argument("--page-load-strategy=Normal")
        webBot.options = webBotDef_options
        webBot.browse("https://jornadarpa.com.br/pythonstudio/exercicios/lab100/lab100.html")

        # DisplayName: Mapeamento de Elementos 

        # Sequence: Element list

        # Find Element Activity
        # Displayname: Find_Element
        botaopf = webBot.find_element(selector="pf", by=By.ID, waiting_time=1000, ensure_visible=False, ensure_clickable=False)

        # Find Element Activity
        # Displayname: Find_Element
        botaopj = webBot.find_element(selector="pj", by=By.ID, waiting_time=1000, ensure_visible=False, ensure_clickable=False)

        # Find Element Activity
        # Displayname: Find_Element
        campo_Nome = webBot.find_element(selector="nome", by=By.ID, waiting_time=1000, ensure_visible=False, ensure_clickable=False)

        # Find Element Activity
        # Displayname: Find_Element
        campo_Documento = webBot.find_element(selector="documento", by=By.ID, waiting_time=1000, ensure_visible=False, ensure_clickable=False)

        # Find Element Activity
        # Displayname: Find_Element
        batao_Confirmar = webBot.find_element(selector="/html/body/div[3]/form/button", by=By.XPATH, waiting_time=1000, ensure_visible=False, ensure_clickable=False)

        # ForEach Activity
        # Displayname: Cadastra os dados no formulário web
        for linha in lista_fornecedores:
            # Sequence: Body

            # DisplayName: Form_Element_Action_Web

            # Sequence: Action list

            # Sequence: Conditional Structure

            # If Activity
            # Displayname: If Condition
            if linha[0] ==  "PF":
                # Sequence: Body

                # Click Activity
                # Displayname: Click in botaoPF element
                botaoPF.click()


            # Else Activity
            # Displayname: Else
            else:
                # Sequence: Body

                # Click Activity
                # Displayname: Click in botaopj element
                botaoPJ.click()


            # Type Into Activity
            # Displayname: Type Into campo_Nome field
            campo_Nome.send_keys(linha[1])

            # Type Into Activity
            # Displayname: Type Into campo_Documento field
            campo_Documento.send_keys(linha[2])

            # Click Activity
            # Displayname: Click in batao_Confirmar element
            batao_Confirmar.click()


        # Sleep Activity
        # Displayname: Sleep
        time.sleep((10000)/1000.0)


        return
if __name__ == '__main__':
    bot = Bot()
    bot.bot()
